# Étape 1 : construire le JAR avec Maven et Java 17
FROM maven:3.9.9-eclipse-temurin-17 AS builder
WORKDIR /app
COPY pom.xml .
COPY src ./src
# Le test d'intégration d'origine exige une base MySQL déjà disponible.
RUN mvn -B clean package -DskipTests

# Étape 2 : image d'exécution
FROM eclipse-temurin:17-jre
WORKDIR /app
COPY --from=builder /app/target/app.jar /app/app.jar
EXPOSE 8085
ENTRYPOINT ["java", "-jar", "/app/app.jar"]
