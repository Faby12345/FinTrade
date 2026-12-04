FROM maven:3.9-eclipse-temurin-21 AS build

WORKDIR /build
COPY trading-server/pom.xml ./pom.xml
COPY trading-server/src ./src
RUN mvn -q package dependency:copy-dependencies \
    -DincludeScope=runtime \
    -DoutputDirectory=target/dependency

FROM eclipse-temurin:21-jre

WORKDIR /app
COPY --from=build /build/target/classes ./classes
COPY --from=build /build/target/dependency ./lib

EXPOSE 9090
ENTRYPOINT ["java", "-cp", "/app/classes:/app/lib/*", "ro.scribemed.Main"]
