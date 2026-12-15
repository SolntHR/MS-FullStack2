# Sonido Vivo – Backend (microservicios Spring Boot)

Backend de la tienda online de instrumentos musicales **Sonido Vivo**. Está formado por cinco microservicios Spring Boot, un servidor de descubrimiento Eureka y un API Gateway. Cada microservicio tiene su propia base de datos MySQL, versionada con Flyway, y su documentación en Swagger.

- Frontend React: https://github.com/SolntHR/Sonido_Vivo2
- Asignatura: DSY1104 Desarrollo Fullstack II – Duoc UC
- Equipo: Solange Hernández y Matías Mazzo

## Arquitectura

```
Frontend React (5173) ──► API Gateway (8090) ──► usuarios   (8081)  BD usuarios
                                │            ├─► inventario (8083)  BD inventario
                                │            ├─► carrito    (8084)  BD carrito ──► inventario (stock y precio)
                                │            ├─► contacto   (8085)  BD contacto
                                │            └─► noticias   (8086)  BD noticias
                                ▼
                        Eureka Server (8761)  (registro y descubrimiento de servicios)
```

| Servicio | Puerto | Responsabilidad | Swagger |
| --- | --- | --- | --- |
| eureka-server | 8761 | Registro y descubrimiento de servicios | – |
| api-gateway | 8090 | Punto de entrada único, enrutamiento (`lb://`) y CORS | – |
| usuarios | 8081 | Registro, login con JWT, perfil y administración de cuentas | http://localhost:8081/swagger-ui.html |
| inventario | 8083 | Productos y categorías (catálogo y mantenedor) | http://localhost:8083/swagger-ui.html |
| carrito | 8084 | Carrito por usuario; valida stock con inventario | http://localhost:8084/swagger-ui.html |
| contacto | 8085 | Mensajes de contacto y respuesta del administrador | http://localhost:8085/swagger-ui.html |
| noticias | 8086 | Publicaciones del blog | http://localhost:8086/swagger-ui.html |

## Tecnologías

- Java 21, Spring Boot 4, Spring Cloud 2025.1 (Gateway, Netflix Eureka)
- Spring Data JPA + MySQL 8 (Laragon)
- Flyway (migraciones en `src/main/resources/db/migracion`)
- Spring Security como OAuth2 Resource Server con JWT (HS256) y contraseñas con BCrypt
- springdoc-openapi (Swagger UI)
- JUnit 5 + Mockito para pruebas unitarias

## Requisitos

- JDK 21 o superior
- Apache Maven 3.9 o superior
- Laragon con MySQL 8 en `localhost:3306`, usuario `root` sin contraseña (las bases de datos se crean solas al iniciar cada servicio)

## Ejecución

1. Abrir Laragon y presionar **Iniciar todo**.
2. Iniciar cada servicio en una terminal distinta, desde su carpeta, con `mvn spring-boot:run`, en este orden:
   1. `eureka-server`
   2. `usuarios`
   3. `inventario`
   4. `carrito`
   5. `contacto`
   6. `noticias`
   7. `api-gateway`
3. Verificar en http://localhost:8761 que los seis servicios aparezcan en estado **UP**.

Al iniciar, Flyway crea las tablas y carga los datos iniciales. El historial de migraciones queda en la tabla `flyway_schema_history` de cada base de datos.

### Variables de entorno (opcionales)

| Variable | Valor por defecto | Uso |
| --- | --- | --- |
| `JWT_SECRET` | clave de desarrollo | Clave para firmar y validar los JWT. Debe ser la misma en los 5 microservicios y tener al menos 32 caracteres |
| `JWT_EXPIRACION` | `7200` | Duración del token en segundos (solo usuarios) |
| `DB_USERNAME` / `DB_PASSWORD` | `root` / vacío | Credenciales de MySQL |
| `FRONTEND_URL` | `http://localhost:5173` | Origen permitido por CORS en el Gateway |

## Cuentas de prueba

| Rol | Correo | Contraseña |
| --- | --- | --- |
| Administrador | admin@sonidovivo.cl | Admin1234 |
| Cliente | cliente@sonidovivo.cl | Cliente1234 |

Las contraseñas se guardan con BCrypt; en el login se envía la contraseña en texto plano y el backend la compara con el hash.

## Seguridad

- `POST /auth/login` entrega un JWT firmado con HS256 con los claims `sub` (id), `rol`, `correo` y `nombre`, válido por 2 horas.
- Cada microservicio valida el token con la misma clave y transforma el claim `rol` en la autoridad `ROLE_<ROL>`.
- Sin token o con token vencido la respuesta es **401**; con token válido pero sin el rol requerido, **403**.

| Servicio | Público | Requiere token | Solo Administrador |
| --- | --- | --- | --- |
| usuarios | `POST /auth/registro`, `POST /auth/login` | `/usuarios/perfil`, `PATCH`/`DELETE /usuarios/{id}` (solo la cuenta propia) | `GET /usuarios`, `GET /usuarios/{id}`, `POST /usuarios` |
| inventario | `GET /productos/**`, `GET /categorias/**` | – | `POST`, `PATCH`, `DELETE` de productos y categorías |
| carrito | – | Todas las rutas (cada usuario solo ve su carrito) | – |
| contacto | `POST /contactos` | `GET /contactos/mios` | `GET /contactos`, `PATCH`, `DELETE` |
| noticias | `GET /noticias/**` | – | `POST`, `PATCH`, `DELETE` |

## Pruebas en Swagger con token

1. Abrir el Swagger de usuarios (http://localhost:8081/swagger-ui.html) y ejecutar `POST /auth/login`:
   ```json
   { "correo": "admin@sonidovivo.cl", "password": "Admin1234" }
   ```
2. Copiar solo el valor del campo `token` de la respuesta.
3. Abrir el Swagger del servicio a probar (por ejemplo inventario, http://localhost:8083/swagger-ui.html), presionar **Authorize** y pegar el token **sin** escribir `Bearer`.
4. Los endpoints con candado envían la cabecera `Authorization: Bearer <token>`. Ejemplo, `POST /productos`:
   ```json
   {
     "codigo": "PR001",
     "nombreproducto": "Pedal Nuevo",
     "categoria": "Pedales de Efectos",
     "marca": "Boss",
     "modelo": "DS-1",
     "precio": 59990,
     "stock": 5,
     "descripcion": "Creado desde Swagger",
     "imagen": "/img/accesorios/pedal-nuevo.png"
   }
   ```
   Responde **201** y el producto aparece en la tabla `producto` (HeidiSQL) y en el catálogo web.

El campo `imagen` guarda la ruta de una imagen dentro de `public/img` del frontend o una URL. Swagger conserva el token al recargar la página (`springdoc.swagger-ui.persist-authorization=true`).

## Pruebas unitarias

Desde la carpeta de cada microservicio:

```
mvn test
```

| Microservicio | Clase | Pruebas |
| --- | --- | --- |
| usuarios | `UsuarioServiceTest` + `contextLoads` | 6 |
| inventario | `ProductoServiceTest` + `contextLoads` | 6 |
| carrito | `CarritoServiceTest` + `contextLoads` | 7 |
| contacto | `ContactoServiceTest` | 5 |
| noticias | `NoticiaServiceTest` | 5 |

Las pruebas de servicio usan Mockito para simular los repositorios. La prueba `contextLoads` de usuarios e inventario necesita MySQL (Laragon) encendido; la de carrito usa una base H2 en memoria.

## Estructura de cada microservicio

```
src/main/java/cl/sonidovivo/<servicio>/
├── config/        SwaggerConfig (OpenAPI y esquema bearerAuth)
├── controller/    Endpoints REST
├── dto/           Datos de entrada y salida (records con validaciones)
├── exception/     Excepciones y manejador global de errores
├── model/         Entidades JPA
├── repository/    Repositorios Spring Data
├── security/      SecurityConfig (reglas por rol y validación del JWT)
└── service/       Lógica de negocio
src/main/resources/
├── application.properties
└── db/migracion/  Scripts Flyway (V1__..., V2__...)
```

## Formato de errores

Todos los servicios responden los errores con el mismo formato:

```json
{ "status": 400, "mensaje": "Datos inválidos", "errores": { "precio": "El precio mínimo debe ser 1." }, "fecha": "..." }
```
