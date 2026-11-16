# Agrobebedero-backend – Microservicios AgroBebederos

Backend de la aplicación móvil **AgroBebederos** (control sanitario de bebederos en granjas avícolas). Está formado por tres microservicios independientes en Spring Boot, cada uno con su propia base de datos MySQL. La app Android los consume con Retrofit.

- Asignatura: DSY1105 · Desarrollo de Aplicaciones Móviles (Duoc UC)
- Repositorio de la app: https://github.com/solange1988/MiApp_GrupoX

## Integrantes

| Nombre | Usuario de GitHub |
|---|---|
| Solange Valladares | solange1988 |
| José Cardoza | Josecardoza12 |

## Microservicios

| Microservicio | Responsabilidad | Puerto | Base de datos | Tabla |
|---|---|---|---|---|
| `ms-instalaciones` | Granjas, galpones y líneas de bebederos | 8081 | `db_instalaciones` | `linea_bebedero` |
| `ms-monitoreo` | Mediciones de temperatura y alertas | 8082 | `db_monitoreo` | `medicion` |
| `ms-flushing` | Registros de lavado (flushing) de las líneas | 8083 | `db_flushing` | `registro_flushing` |

El estado de una medición lo calcula `ms-monitoreo`: menos de 27 °C es Normal, de 27 °C a 29,9 °C es Advertencia y desde 30 °C es Crítico.

## Tecnologías

- Java 21
- Spring Boot 4.1.2 (Web, Data JPA)
- Maven (wrapper incluido: `mvnw`)
- MySQL (Laragon)
- Flyway (migraciones `V1` crea la tabla y `V2` carga datos de ejemplo)
- springdoc-openapi (Swagger UI)

## Estructura de cada microservicio

```
src/main/java/com/example/ms_<nombre>/
├── config/        CorsConfig y OpenApiConfig (Swagger)
├── controller/    Endpoints REST
├── exception/     GlobalExceptionHandler (@RestControllerAdvice)
├── model/         Entidades JPA
├── repository/    Interfaces JpaRepository
└── service/       Lógica de negocio
src/main/resources/
├── application.properties
└── db/migration/  V1__crear_tabla_*.sql y V2__datos_iniciales.sql
```

## Endpoints

### ms-instalaciones (:8081)

| Método | Ruta | Descripción |
|---|---|---|
| GET | `/api/lineas?granja=&galpon=` | Lista líneas (filtros opcionales) |
| GET | `/api/lineas/{id}` | Obtiene una línea |
| GET | `/api/lineas/granjas` | Lista de granjas |
| GET | `/api/lineas/galpones?granja=` | Galpones de una granja |
| POST | `/api/lineas` | Crea una línea |
| PUT | `/api/lineas/{id}` | Actualiza una línea |
| DELETE | `/api/lineas/{id}` | Elimina una línea |

### ms-monitoreo (:8082)

| Método | Ruta | Descripción |
|---|---|---|
| GET | `/api/mediciones` | Lista mediciones |
| GET | `/api/mediciones/{id}` | Obtiene una medición |
| GET | `/api/mediciones/linea/{lineaId}` | Histórico de una línea |
| POST | `/api/mediciones` | Registra una medición (calcula el estado) |
| PUT | `/api/mediciones/{id}` | Actualiza una medición |
| DELETE | `/api/mediciones/{id}` | Elimina una medición |
| GET | `/api/alertas?nivel=` | Alertas (Advertencia o Crítico) derivadas de las mediciones |

### ms-flushing (:8083)

| Método | Ruta | Descripción |
|---|---|---|
| GET | `/api/flushing` | Lista registros de flushing |
| GET | `/api/flushing/{id}` | Obtiene un registro |
| POST | `/api/flushing` | Crea un registro |
| PUT | `/api/flushing/{id}` | Actualiza un registro |
| DELETE | `/api/flushing/{id}` | Elimina un registro |

### Documentación Swagger

- ms-instalaciones: http://localhost:8081/swagger-ui.html
- ms-monitoreo: http://localhost:8082/swagger-ui.html
- ms-flushing: http://localhost:8083/swagger-ui.html

### Manejo de errores

Cada microservicio tiene un `GlobalExceptionHandler` que responde en JSON con el código HTTP correspondiente: 404 cuando el recurso no existe, 400 cuando faltan datos o parámetros, y 500 ante errores inesperados.

## Cómo ejecutar

### Requisitos

- JDK 21
- Laragon con MySQL (usuario `root`, sin contraseña, puerto 3306)
- IntelliJ IDEA (o Maven por consola)

### Pasos

1. Iniciar MySQL desde Laragon.
2. Crear las tres bases de datos (por ejemplo en HeidiSQL):
   ```sql
   CREATE DATABASE db_instalaciones;
   CREATE DATABASE db_monitoreo;
   CREATE DATABASE db_flushing;
   ```
   Las tablas y los datos de ejemplo los crea Flyway al iniciar cada microservicio.
3. Clonar el repositorio:
   ```
   git clone https://github.com/Josecardoza12/Agrobebedero-backend.git
   ```
4. Levantar cada microservicio (desde IntelliJ con la clase `Ms...Application`, o por consola):
   ```
   cd ms-instalaciones && ./mvnw spring-boot:run
   cd ms-monitoreo     && ./mvnw spring-boot:run
   cd ms-flushing      && ./mvnw spring-boot:run
   ```
5. Verificar en el navegador, por ejemplo: http://localhost:8081/api/lineas
6. Ejecutar la app Android. El emulador accede a los microservicios con la IP `10.0.2.2`.

## Organización del trabajo

- Ramas `feature/*` por microservicio o funcionalidad, con Pull Request a `main`.
- Planificación en Trello: https://trello.com/b/45xADP7N/agrobebederos-backend
