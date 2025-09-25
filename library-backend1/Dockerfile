# Use OpenJDK 17 as base
FROM openjdk:17-jdk-slim

# Add a volume pointing to /tmp
VOLUME /tmp

# Copy the jar file (after building the project)
COPY target/library-backend-0.0.1-SNAPSHOT.jar app.jar

# Expose port 8082 (or your backend port)
EXPOSE 8082

# Run the jar file
ENTRYPOINT ["java","-jar","/app.jar"]
