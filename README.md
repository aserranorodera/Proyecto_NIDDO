# Proyecto_NIDDO

Aplicación web de gestión compartida del hogar (tareas, roles, gastos compartidos y planificación semanal).

## Requisitos previos

- **Java 17 (LTS)**
- **Docker** y **Docker Compose** (para MySQL 8.0)

## Arrancar el proyecto desde un clon nuevo

1. Clonar el repositorio y entrar en el directorio:
   ```bash
   git clone <URL_DEL_REPOSITORIO>
   cd Proyecto_NIDDO
   ```

2. (Opcional) Copiar el archivo de variables de entorno si necesitas personalizar credenciales:
   ```bash
   cp .env.example .env
   ```

3. Levantar la base de datos MySQL 8.0 con Docker Compose:
   ```bash
   docker compose up -d
   ```

4. Arrancar la aplicación Spring Boot con Maven Wrapper:
   ```bash
   ./mvnw spring-boot:run
   ```

## Ejecutar las pruebas

Con MySQL 8.0 levantado (`docker compose up -d`), ejecuta:

```bash
./mvnw test
```
