# syntax=docker/dockerfile:1

# ---------- Stage 1: build ----------
FROM maven:3.9-eclipse-temurin-21 AS build
WORKDIR /workspace

# Сначала только pom.xml — зависимости кешируются отдельным слоем
COPY pom.xml .
RUN mvn -B -q dependency:go-offline

# Потом исходники и сборка jar
COPY src ./src
RUN mvn -B -q package -DskipTests

# Распаковываем jar на слои (dependencies / loader / snapshot / application)
RUN java -Djarmode=tools -jar target/app.jar extract --layers --launcher --destination extracted

# ---------- Stage 2: runtime ----------
FROM eclipse-temurin:21-jre-alpine AS runtime
WORKDIR /app

# Не запускаем приложение от root
RUN addgroup -S spring && adduser -S spring -G spring
USER spring:spring

# Слои копируются от редко меняющихся к часто меняющимся
COPY --from=build /workspace/extracted/dependencies/ ./
COPY --from=build /workspace/extracted/spring-boot-loader/ ./
COPY --from=build /workspace/extracted/snapshot-dependencies/ ./
COPY --from=build /workspace/extracted/application/ ./

EXPOSE 8080
ENV JAVA_OPTS="-XX:MaxRAMPercentage=75.0"

HEALTHCHECK --interval=15s --timeout=3s --start-period=40s --retries=5 \
  CMD wget -qO- http://localhost:8080/actuator/health | grep -q '"status":"UP"' || exit 1

ENTRYPOINT ["sh", "-c", "exec java $JAVA_OPTS org.springframework.boot.loader.launch.JarLauncher"]
