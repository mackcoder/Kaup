FROM maven:3.9-eclipse-temurin-17@sha256:1a352420f7aba21f5ad08df31bab55f74c013fb491f1ae8ab1dd7ff9ed698584 AS build
WORKDIR /app
COPY pom.xml .

RUN mvn -B dependency:go-offline
COPY src ./src

RUN mvn -B clean package -DskipTests

FROM eclipse-temurin:17-jre-noble@sha256:f6a19c1962bad247c71c7a265ea3bd4798a09791fd09b5b43ef91cca6c70902e

# Tesseract 5 + idioma português + bibliotecas que o Tess4J carrega
RUN apt-get update \
    && apt-get install -y --no-install-recommends \
        tesseract-ocr tesseract-ocr-por curl \
    && ln -s libtesseract.so.5 /usr/lib/$(uname -m)-linux-gnu/libtesseract.so \
    && rm -rf /var/lib/apt/lists/*

# Sem root: se algo no processo for explorado, não há poderes de administrador no container.
RUN useradd --system --uid 10001 --no-create-home kaup

WORKDIR /app
COPY --from=build /app/target/app.jar app.jar
USER kaup
EXPOSE 8080

HEALTHCHECK --interval=30s --timeout=3s --start-period=90s --retries=3 \
    CMD curl -fsS http://localhost:8080/api/analise/health || exit 1

CMD ["java", "-XX:MaxRAMPercentage=55", "-XX:+ExitOnOutOfMemoryError", "-jar", "app.jar"]
