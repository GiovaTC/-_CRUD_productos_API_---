# -_CRUD_productos_API_--- :.
CRUD Productos API --- Java 21, IntelliJ IDEA y Oracle Database 19c.

<img width="1254" height="1254" alt="image" src="https://github.com/user-attachments/assets/29af99f0-de6a-4c13-8300-f7df4ecd4791" />  

```

Proyecto de ejemplo para construir y probar un servicio web REST CRUD de
productos con Java 21, Spring Boot, Maven y Oracle Database 19c. Las
pruebas se realizan con Postman o con SOAP UI configurado como cliente
REST.

Alcance: este proyecto expone una API REST que intercambia JSON.
SOAP UI puede probar endpoints REST, pero eso no convierte la
aplicación en un servicio SOAP ni genera un WSDL. Una implementación
SOAP real sería una ampliación independiente.

1. Tecnologías
  Tecnología           Versión / configuración
  Java                 JDK 21
IDE                  IntelliJ IDEA
Spring Boot          3.5.7
Maven                Wrapper de Maven o Maven 3.x
Base de datos        Oracle Database 19c
Driver               Oracle JDBC ojdbc11 23.6.0.24.10
Cliente de pruebas   Postman o SOAP UI (REST)

2. Funcionalidades
  Operación             Método   Endpoint                Respuesta habitual
  Listar productos      GET      /api/productos        200 OK
Consultar por ID      GET      /api/productos/{id}   200 OK
Crear producto        POST     /api/productos        201 Created
Actualizar producto   PUT      /api/productos/{id}   200 OK
Eliminar producto     DELETE   /api/productos/{id}   204 No Content

También se manejan errores de validación (400) y productos inexistentes
(404).

3. Crear el proyecto en IntelliJ IDEA
  1. Selecciona File → New → Project → Spring Initializr.
  2. Configura:
   - Name: crud_productos_api
   - Group: com.crud
   - Artifact: crud_productos_api
   - Package: com.crud.productos
   - Language: Java
   - Type: Maven
   - Packaging: Jar
   - Java: 21
  3. Agrega las dependencias:
   - Spring Web
   - Spring Data JPA
   - Validation
  4. Finaliza y espera a que Maven descargue las dependencias.
  5. Reemplaza el pom.xml y crea las clases indicadas en la estructura
   siguiente.
  El driver Oracle se declara directamente en el pom.xml.

4. Estructura del proyecto
crud_productos_api/
├── pom.xml
└── src/
    └── main/
        ├── java/
        │   └── com/crud/productos/
        │       ├── CrudProductosApiApplication.java
        │       ├── controller/
        │       │   └── ProductoController.java
        │       ├── entity/
        │       │   └── Producto.java
        │       ├── exception/
        │       │   ├── GlobalExceptionHandler.java
        │       │   └── RecursoNoEncontradoException.java
        │       ├── repository/
        │       │   └── ProductoRepository.java
        │       └── service/
        │           └── ProductoService.java
        └── resources/
            └── application.properties

5. Código completo
5.1 pom.xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
         https://maven.apache.org/xsd/maven-4.0.0.xsd">

    <modelVersion>4.0.0</modelVersion>

    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>3.5.7</version>
        <relativePath/>
    </parent>

    <groupId>com.crud</groupId>
    <artifactId>crud_productos_api</artifactId>
    <version>1.0.0</version>
    <name>crud_productos_api</name>
    <description>Servicio Web CRUD Java y Oracle 19c</description>

    <properties>
        <java.version>21</java.version>
    </properties>

    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>

        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-data-jpa</artifactId>
        </dependency>

        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-validation</artifactId>
        </dependency>

        <dependency>
            <groupId>com.oracle.database.jdbc</groupId>
            <artifactId>ojdbc11</artifactId>
            <version>23.6.0.24.10</version>
            <scope>runtime</scope>
        </dependency>

        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-test</artifactId>
            <scope>test</scope>
        </dependency>
    </dependencies>

    <build>
        <plugins>
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
            </plugin>
        </plugins>
    </build>
</project>

5.2 src/main/resources/application.properties
Ajusta usuario, contraseña y URL según tu instalación Oracle. El ejemplo
supone Oracle local, puerto 1521, servicio orcl.
spring.application.name=crud_productos_api
server.port=8080

spring.datasource.url=jdbc:oracle:thin:@localhost:1521/orcl
spring.datasource.username=CRUD_PRODUCTOS
spring.datasource.password=CAMBIAR_POR_TU_PASSWORD
spring.datasource.driver-class-name=oracle.jdbc.OracleDriver

spring.jpa.hibernate.ddl-auto=validate
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.format_sql=true
spring.jpa.database-platform=org.hibernate.dialect.OracleDialect
ddl-auto=validate hace que Hibernate valide el esquema existente; no
crea ni modifica tablas. Por eso debes ejecutar primero el SQL de la
sección 6.

5.3 CrudProductosApiApplication.java
Ruta:
src/main/java/com/crud/productos/CrudProductosApiApplication.java
package com.crud.productos;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class CrudProductosApiApplication {

    public static void main(String[] args) {
        SpringApplication.run(CrudProductosApiApplication.class, args);
    }
}

5.4 entity/Producto.java
package com.crud.productos.entity;

import jakarta.persistence.*;
import java.math.BigDecimal;

@Entity
@Table(name = "PRODUCTOS")
public class Producto {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    @Column(name = "ID_PRODUCTO")
    private Long idProducto;

    @Column(name = "NOMBRE", nullable = false, length = 100)
    private String nombre;

    @Column(name = "DESCRIPCION", length = 250)
    private String descripcion;

    @Column(name = "PRECIO", nullable = false, precision = 12, scale = 2)
    private BigDecimal precio;

    @Column(name = "STOCK", nullable = false)
    private Integer stock;

    @Column(name = "ESTADO", nullable = false, length = 20)
    private String estado;

    public Producto() {
    }

    public Long getIdProducto() {
        return idProducto;
    }

    public void setIdProducto(Long idProducto) {
        this.idProducto = idProducto;
    }

    public String getNombre() {
        return nombre;
    }

    public void setNombre(String nombre) {
        this.nombre = nombre;
    }

    public String getDescripcion() {
        return descripcion;
    }

    public void setDescripcion(String descripcion) {
        this.descripcion = descripcion;
    }

    public BigDecimal getPrecio() {
        return precio;
    }

    public void setPrecio(BigDecimal precio) {
        this.precio = precio;
    }

    public Integer getStock() {
        return stock;
    }

    public void setStock(Integer stock) {
        this.stock = stock;
    }

    public String getEstado() {
        return estado;
    }

    public void setEstado(String estado) {
        this.estado = estado;
    }
}

5.5 repository/ProductoRepository.java
package com.crud.productos.repository;

import com.crud.productos.entity.Producto;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.stereotype.Repository;

@Repository
public interface ProductoRepository extends JpaRepository<Producto, Long> {
}

5.6 exception/RecursoNoEncontradoException.java
package com.crud.productos.exception;

public class RecursoNoEncontradoException extends RuntimeException {

    public RecursoNoEncontradoException(String mensaje) {
        super(mensaje);
    }
}

5.7 service/ProductoService.java
package com.crud.productos.service;

import com.crud.productos.entity.Producto;
import com.crud.productos.exception.RecursoNoEncontradoException;
import com.crud.productos.repository.ProductoRepository;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.util.List;

@Service
@Transactional
public class ProductoService {

    private final ProductoRepository repository;

    public ProductoService(ProductoRepository repository) {
        this.repository = repository;
    }

    @Transactional(readOnly = true)
    public List<Producto> listar() {
        return repository.findAll();
    }

    @Transactional(readOnly = true)
    public Producto buscarPorId(Long id) {
        return repository.findById(id)
                .orElseThrow(() ->
                        new RecursoNoEncontradoException(
                                "Producto no encontrado: " + id
                        )
                );
    }

    public Producto crear(Producto producto) {
        producto.setIdProducto(null);
        return repository.save(producto);
    }

    public Producto actualizar(Long id, Producto datos) {
        Producto producto = buscarPorId(id);

        producto.setNombre(datos.getNombre());
        producto.setDescripcion(datos.getDescripcion());
        producto.setPrecio(datos.getPrecio());
        producto.setStock(datos.getStock());
        producto.setEstado(datos.getEstado());

        return repository.save(producto);
    }

    public void eliminar(Long id) {
        Producto producto = buscarPorId(id);
        repository.delete(producto);
    }
}

5.8 controller/ProductoController.java
package com.crud.productos.controller;

import com.crud.productos.entity.Producto;
import com.crud.productos.service.ProductoService;
import jakarta.validation.Valid;
import jakarta.validation.constraints.DecimalMin;
import jakarta.validation.constraints.Min;
import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.NotNull;
import jakarta.validation.constraints.Size;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

import java.math.BigDecimal;
import java.util.List;

@RestController
@RequestMapping("/api/productos")
public class ProductoController {

    private final ProductoService service;

    public ProductoController(ProductoService service) {
        this.service = service;
    }

    public record ProductoRequest(
            @NotBlank
            @Size(max = 100)
            String nombre,

            @Size(max = 250)
            String descripcion,

            @NotNull
            @DecimalMin("0.00")
            BigDecimal precio,

            @NotNull
            @Min(0)
            Integer stock,

            @NotBlank
            @Size(max = 20)
            String estado
    ) {
    }

    private Producto convertir(ProductoRequest request) {
        Producto producto = new Producto();
        producto.setNombre(request.nombre());
        producto.setDescripcion(request.descripcion());
        producto.setPrecio(request.precio());
        producto.setStock(request.stock());
        producto.setEstado(request.estado());
        return producto;
    }

    @GetMapping
    public ResponseEntity<List<Producto>> listar() {
        return ResponseEntity.ok(service.listar());
    }

    @GetMapping("/{id}")
    public ResponseEntity<Producto> buscar(@PathVariable Long id) {
        return ResponseEntity.ok(service.buscarPorId(id));
    }

    @PostMapping
    public ResponseEntity<Producto> crear(
            @Valid @RequestBody ProductoRequest request) {

        Producto producto = service.crear(convertir(request));

        return ResponseEntity.status(HttpStatus.CREATED).body(producto);
    }

    @PutMapping("/{id}")
    public ResponseEntity<Producto> actualizar(
            @PathVariable Long id,
            @Valid @RequestBody ProductoRequest request) {

        return ResponseEntity.ok(
                service.actualizar(id, convertir(request))
        );
    }

    @DeleteMapping("/{id}")
    public ResponseEntity<Void> eliminar(@PathVariable Long id) {
        service.eliminar(id);
        return ResponseEntity.noContent().build();
    }
}

5.9 exception/GlobalExceptionHandler.java
package com.crud.productos.exception;

import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.MethodArgumentNotValidException;
import org.springframework.web.bind.annotation.ExceptionHandler;
import org.springframework.web.bind.annotation.RestControllerAdvice;

import java.time.LocalDateTime;
import java.util.Map;

@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(RecursoNoEncontradoException.class)
    public ResponseEntity<Map<String, Object>> noEncontrado(
            RecursoNoEncontradoException ex) {

        return ResponseEntity.status(HttpStatus.NOT_FOUND).body(
                Map.of(
                        "fecha", LocalDateTime.now().toString(),
                        "codigo", 404,
                        "mensaje", ex.getMessage()
                )
        );
    }

    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<Map<String, Object>> datosInvalidos(
            MethodArgumentNotValidException ex) {

        String mensaje = ex.getBindingResult()
                .getFieldErrors()
                .stream()
                .map(error -> error.getField() + ": "
                        + error.getDefaultMessage())
                .findFirst()
                .orElse("Datos inválidos");

        return ResponseEntity.badRequest().body(
                Map.of(
                        "fecha", LocalDateTime.now().toString(),
                        "codigo", 400,
                        "mensaje", mensaje
                )
        );
    }
}

6. Base de datos Oracle 19c
6.1 Crear usuario
Conéctate como administrador (SYSTEM u otro usuario autorizado) y
ejecuta:
CREATE USER CRUD_PRODUCTOS IDENTIFIED BY "Crud123";

GRANT CREATE SESSION, CREATE TABLE TO CRUD_PRODUCTOS;

ALTER USER CRUD_PRODUCTOS QUOTA UNLIMITED ON USERS;
En un entorno productivo, utiliza una contraseña segura y privilegios
mínimos. No uses la contraseña de ejemplo.

6.2 Crear tabla
Desconéctate del administrador y conéctate como CRUD_PRODUCTOS.
Ejecuta:
CREATE TABLE PRODUCTOS (
    ID_PRODUCTO NUMBER GENERATED BY DEFAULT AS IDENTITY,
    NOMBRE VARCHAR2(100) NOT NULL,
    DESCRIPCION VARCHAR2(250),
    PRECIO NUMBER(12,2) NOT NULL,
    STOCK NUMBER(10) DEFAULT 0 NOT NULL,
    ESTADO VARCHAR2(20) DEFAULT 'ACTIVO' NOT NULL,

    CONSTRAINT PK_PRODUCTOS PRIMARY KEY (ID_PRODUCTO),
    CONSTRAINT CK_PRODUCTOS_PRECIO CHECK (PRECIO >= 0),
    CONSTRAINT CK_PRODUCTOS_STOCK CHECK (STOCK >= 0)
);

6.3 Insertar datos iniciales
INSERT INTO PRODUCTOS
    (NOMBRE, DESCRIPCION, PRECIO, STOCK, ESTADO)
VALUES
    ('Portatil Lenovo', 'Portatil Intel Core i7', 3500000, 10, 'ACTIVO');

INSERT INTO PRODUCTOS
    (NOMBRE, DESCRIPCION, PRECIO, STOCK, ESTADO)
VALUES
    ('Mouse Logitech', 'Mouse inalambrico', 85000, 25, 'ACTIVO');

INSERT INTO PRODUCTOS
    (NOMBRE, DESCRIPCION, PRECIO, STOCK, ESTADO)
VALUES
    ('Teclado mecanico', 'Teclado USB', 180000, 15, 'ACTIVO');

COMMIT;

Verifica:
SELECT * FROM PRODUCTOS ORDER BY ID_PRODUCTO;

7. Ejecutar desde IntelliJ IDEA
  1. Verifica que Oracle esté iniciado y que el servicio orcl esté
   disponible.
  2. Comprueba las credenciales en application.properties.
  3. En IntelliJ, abre el panel Maven y pulsa Reload All Maven
   Projects.
  4. Configura el Project SDK y el Maven Runner con JDK 21.
  5. Abre CrudProductosApiApplication.java.
  6. Pulsa el botón Run.

La aplicación debe iniciar en:
http://localhost:8080
Endpoint principal:
http://localhost:8080/api/productos
En la consola deberías ver que Spring Boot inició Tomcat en el puerto
8080. Si el puerto está ocupado, cambia server.port en
application.properties.

8. Pruebas con Postman
Para todas las solicitudes con cuerpo JSON, selecciona Body → raw →
JSON y agrega el encabezado:
Content-Type: application/json

8.1 GET --- listar todos
- Método: GET
- URL:
http://localhost:8080/api/productos
Respuesta esperada: 200 OK.

Ejemplo:
[
  {
    "idProducto": 1,
    "nombre": "Portatil Lenovo",
    "descripcion": "Portatil Intel Core i7",
    "precio": 3500000,
    "stock": 10,
    "estado": "ACTIVO"
  }
]
Los identificadores reales dependen de los datos de tu tabla.

8.2 GET --- consultar por ID
- Método: GET
- URL:
http://localhost:8080/api/productos/1
Respuesta: 200 OK si existe; 404 Not Found si no existe.

8.3 POST --- crear producto
- Método: POST
- URL:
http://localhost:8080/api/productos
Body:
{
  "nombre": "Monitor Samsung",
  "descripcion": "Monitor LED 27 pulgadas",
  "precio": 950000,
  "stock": 20,
  "estado": "ACTIVO"
}

Respuesta esperada: 201 Created, con el producto guardado y su ID
generado por Oracle.

8.4 PUT --- actualizar producto
- Método: PUT
- URL:
http://localhost:8080/api/productos/1
Body:
{
  "nombre": "Portatil Lenovo ThinkPad",
  "descripcion": "Intel Core i7 16GB RAM",
  "precio": 4200000,
  "stock": 8,
  "estado": "ACTIVO"
}
Respuesta esperada: 200 OK.

El ejemplo reemplaza todos los campos editables. Envía el objeto
completo.

8.5 DELETE --- eliminar producto
- Método: DELETE
- URL:
http://localhost:8080/api/productos/1
Respuesta esperada: 204 No Content.

Verifica después con GET que el producto ya no aparezca.

9. Pruebas desde SOAP UI como cliente REST
SOAP UI también permite crear solicitudes REST. En este proyecto se
utiliza esa funcionalidad:
  1. Abre SOAP UI.
  2. Selecciona File → New REST Project.
  3. Introduce la URL base:
    http://localhost:8080/api/productos
  4. Crea solicitudes con los métodos GET, POST, PUT y DELETE.
  5. Para POST y PUT, selecciona el cuerpo JSON e incluye
   Content-Type: application/json.
  6. Ejecuta cada solicitud y revisa el código HTTP y la respuesta.

Ejemplos de URL:
GET     http://localhost:8080/api/productos
GET     http://localhost:8080/api/productos/1
POST    http://localhost:8080/api/productos
PUT     http://localhost:8080/api/productos/1
DELETE  http://localhost:8080/api/productos/1

Nota: no existe un WSDL para esta aplicación REST. Para practicar
SOAP/XML/WSDL habría que agregar una interfaz SOAP, por ejemplo con
Spring Web Services, que reutilice ProductoService.

10. Códigos HTTP esperados
  Código   Significado   Caso
  200      OK            Consulta o actualización exitosa
201      Created       Producto creado
204      No Content    Producto eliminado
400      Bad Request   JSON o validación incorrecta
404      Not Found     ID de producto inexistente

11. Problemas frecuentes
Error de conexión con Oracle
Comprueba: - Que Oracle Database esté iniciado. - Que el listener esté
activo. - Que localhost:1521/orcl sea el host, puerto y service name
correctos. - Que el usuario y contraseña sean válidos.
Error ORA-01017
Usuario o contraseña incorrectos. Verifica las credenciales de
CRUD_PRODUCTOS.
Error ORA-00942: table or view does not exist
La tabla no existe en el esquema configurado o la aplicación está
conectándose con otro usuario. Ejecuta SELECT USER FROM DUAL y
verifica SELECT * FROM PRODUCTOS.
Error de validación de Hibernate
Comprueba que los nombres, tipos, longitudes y nulabilidad de las
columnas coincidan con la entidad Producto y con el SQL de creación.
Error de puerto ocupado
Cambia el puerto:
server.port=8081
Y utiliza http://localhost:8081/api/productos.
Error 400 en POST o PUT
Verifica que: - El cuerpo sea JSON válido. - nombre y estado no
estén vacíos. - precio y stock estén presentes y sean números. -
precio y stock no sean negativos. - El encabezado Content-Type sea
application/json.

12. Comandos Maven
En la terminal, desde la carpeta raíz:
mvn clean
mvn test
mvn spring-boot:run

Para generar el JAR:
mvn clean package
Para ejecutar el JAR:
java -jar target/crud_productos_api-1.0.0.jar

13. Seguridad y consideraciones
- No publiques contraseñas reales en GitHub.
- Usa variables de entorno o un gestor de secretos para las
  credenciales.
- Configura autenticación y autorización antes de exponer la API fuera
  de un entorno local.
- Valida también las reglas de negocio en el servicio.
- Configura perfiles de Spring (dev, test, prod) para separar
  ambientes.
- Realiza pruebas de integración contra una base de datos de pruebas
  antes de desplegar.

14. Resumen
Con este proyecto tienes una API REST CRUD en Java 21, desarrollada
desde IntelliJ IDEA, conectada a Oracle Database 19c y preparada para
pruebas con Postman o SOAP UI en modo REST.

Endpoints: /api/productos
Puerto: 8080
Base de datos: Oracle 19c
Formato de intercambio: JSON
:. . / .  
