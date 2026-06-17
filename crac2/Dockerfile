FROM bellsoft/liberica-runtime-container:jdk-crac-musl AS runner

COPY spring-petclinic-4.0.0-SNAPSHOT.jar /app/app.jar
WORKDIR /app
ENTRYPOINT ["java", "-Djdk.crac.collect-fd-stacktraces=true", "-XX:CRaCCheckpointTo=/app/checkpoint", "-jar", "/app/app.jar"]
