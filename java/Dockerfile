FROM eclipse-temurin:17-jdk-alpine
LABEL version="1.0"
WORKDIR /app
COPY . /app
RUN javac calc.java
CMD ["java", "calc"]
