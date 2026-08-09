# Gateway Service

API Gateway responsable del enrutamiento de las peticiones hacia los microservicios de la plataforma bancaria.

## Stack Tecnológico

- Java 17
- Spring Boot 3
- Spring Cloud Gateway
- Spring WebFlux
- Spring Cloud Config
- Eureka Client
- JWT
- Docker

## Prerrequisitos

- JDK 17
- Maven 3.9+
- Config Server
- Eureka Server

## Compilación

```bash
mvn clean package
```

## Ejecución Local

### Perfil DEV

```bash
java -jar target/gateway-service-0.0.1-SNAPSHOT.jar --spring.profiles.active=dev
```

### Perfil QA

```bash
java -jar target/gateway-service-0.0.1-SNAPSHOT.jar --spring.profiles.active=qa
```

### Perfil PROD

```bash
java -jar target/gateway-service-0.0.1-SNAPSHOT.jar --spring.profiles.active=prod
```

## Docker

### Construcción de la Imagen

```bash
docker build -t gateway-service:1.0 .
```

### Ejecución DEV

```bash
docker run \
-e SPRING_PROFILES_ACTIVE=dev \
-p 8080:8080 \
gateway-service:1.0
```

### Ejecución QA

```bash
docker run \
-e SPRING_PROFILES_ACTIVE=qa \
-p 8080:8080 \
gateway-service:1.0
```

### Ejecución PROD

```bash
docker run \
-e SPRING_PROFILES_ACTIVE=prod \
-p 8080:8080 \
gateway-service:1.0
```

## Calidad

### Ejecutar Pruebas

```bash
mvn test
```

### Generar Cobertura

```bash
mvn clean verify
```

### Reporte JaCoCo

```text
target/site/jacoco/index.html
```

## Configuración

La configuración del servicio es administrada mediante Spring Cloud Config Server.

Perfiles soportados:

- dev
- qa
- prod

## Enrutamiento

Servicios publicados:

- AUTH-SERVICE
- CUSTOMER-SERVICE
- PRODUCT-SERVICE
- YANKI-SERVICE

## Seguridad

Autenticación basada en JWT.

## Observabilidad

Endpoints Actuator:

```text
/actuator/health
/actuator/info
```