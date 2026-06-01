# Configuración del Entorno

## Levantamiento de SonarQube

Se ejecutó SonarQube localmente mediante Docker:

```bash
docker run -d \
 --name sonarqube \
 -p 9000:9000 \
 -e SONAR_ES_BOOTSTRAP_CHECKS_DISABLE=true \
 sonarqube:community
```

Verificación:

```bash
docker ps
docker logs -f sonarqube
```

Acceso al dashboard:

```text
http://localhost:9000
```

---

## Generación del Proyecto

El proyecto fue generado utilizando Spring Initializr con las siguientes dependencias:

* Spring Web
* Spring Data JPA
* H2 Database
* Lombok
* Spring Boot Starter Test

---

## Configuración de JaCoCo

Se configuró el plugin JaCoCo en Maven para generar reportes automáticos de cobertura.

Comando ejecutado:

```bash
mvn clean verify
```

Reporte generado:

```text
target/site/jacoco/jacoco.xml
```

---

## Configuración de SonarQube

Archivo `sonar-project.properties`:

```properties
sonar.projectKey=com.universidad:productos-service
sonar.projectName=Productos Service
sonar.projectVersion=1.0

sonar.sources=src/main/java
sonar.tests=src/test/java

sonar.java.binaries=target/classes
sonar.coverage.jacoco.xmlReportPaths=target/site/jacoco/jacoco.xml

sonar.exclusions=**/*Application.java

sonar.host.url=http://localhost:9000
sonar.qualitygate.wait=false
```

Ejecución del análisis:

```bash
mvn clean verify sonar:sonar -Dsonar.token=TOKEN_GENERADO
```

---

# Estado Inicial del Análisis

## Resumen General de SonarQube

| Categoría              | Cantidad | Rating |
| ---------------------- | -------- | ------ |
| Bugs                   | 2        | C      |
| Vulnerabilidades       | 0        | A      |
| Code Smells            | 14       | C      |
| Security Hotspots      | 1        | B      |
| Cobertura              | 36.4%    | —      |
| Duplicación            | 0.0%     | —      |
| Deuda Técnica Estimada | 1h 52min | C      |

## Resultado del Quality Gate

**Estado:** FAILED

Motivos principales:

* Cobertura inferior al 80%.
* Presencia de Bugs de severidad Major.
* Code Smells en código nuevo.

---

# Métricas de Cobertura (JaCoCo)

| Métrica                 | Valor |
| ----------------------- | ----- |
| Instrucciones cubiertas | 36%   |
| Branches cubiertos      | 29%   |
| Líneas cubiertas        | 36.4% |
| Métodos cubiertos       | 44%   |
| Clases cubiertas        | 50%   |

## Análisis de Cobertura

La cobertura obtenida es baja debido a la ausencia de pruebas unitarias suficientes para validar todas las rutas de ejecución de los métodos analizados. El método `getEstado()` y las validaciones del servicio contienen múltiples ramas que no fueron ejecutadas durante las pruebas, afectando directamente los porcentajes de cobertura de ramas y líneas.

---

# Hallazgos Principales Identificados

## Bug 1: Retorno de valor nulo en búsqueda de producto

### Archivo

```text
src/main/java/com/universidad/productosservice/service/ProductoService.java
```

### Línea

42

### Código

```java
public Producto buscar(Long id) {
    return repo.findById(id).orElse(null);
}
```

### Descripción

El método retorna `null` cuando no encuentra un producto. Esta práctica puede provocar excepciones `NullPointerException` en capas superiores de la aplicación.

### Severidad

Major

### Impacto

* Posibles fallos en producción.
* Mayor complejidad para manejo de errores.
* Menor robustez del servicio.

---

## Bug 2: Posible estado inconsistente por valores nulos

### Archivo

```text
src/main/java/com/universidad/productosservice/domain/Producto.java
```

### Línea

18

### Código

```java
if (stock == null) return "DESCONOCIDO";
```

### Descripción

La lógica depende de valores nulos para determinar estados de negocio, lo cual puede ocultar errores de persistencia o validación.

### Severidad

Major

### Impacto

* Estados inconsistentes.
* Posibles errores de lógica de negocio.

---

# Code Smells Detectados

## Code Smell 1: Método con alta complejidad ciclomática

### Archivo

`Producto.java`

### Método

```java
public String getEstado()
```

### Descripción

Contiene múltiples estructuras condicionales consecutivas.

### Severidad

Major

---

## Code Smell 2: Inyección de dependencias mediante atributo

### Archivo

`ProductoService.java`

```java
@Autowired
private ProductoRepository repo;
```

### Descripción

Se recomienda utilizar inyección por constructor.

### Severidad

Minor

---

## Code Smell 3: Nombre de variable poco descriptivo

### Archivo

`ProductoService.java`

```java
private ProductoRepository repo;
```

### Descripción

El nombre no expresa claramente su responsabilidad.

### Severidad

Minor

---

## Code Smell 4: Uso de equals("") para validación

### Archivo

`ProductoService.java`

```java
if (n == null || n.equals(""))
```

### Descripción

Puede reemplazarse por `isBlank()` para mejorar legibilidad.

### Severidad

Minor

---

## Code Smell 5: Comentario TODO pendiente

### Archivo

`ProductoService.java`

```java
// TODO: implementar lógica de categoría y proveedor
```

### Descripción

Representa deuda técnica pendiente.

### Severidad

Minor

---

## Code Smell 6: Método con múltiples responsabilidades

### Archivo

`ProductoService.java`

### Método

```java
procesarProducto()
```

### Descripción

Realiza validación, transformación y persistencia en un único método.

### Severidad

Major

---

## Code Smell 7: Rama potencialmente inalcanzable

### Archivo

`Producto.java`

```java
return "DESCONOCIDO";
```

### Descripción

Existe una ruta de ejecución considerada redundante por el analizador.

### Severidad

Minor

---

# Security Hotspot Detectado

## Security Hotspot 1

### Archivo

`ProductoService.java`

### Descripción

El método procesa información de entrada sin mecanismos formales de validación como Bean Validation (`@Valid`, `@NotNull`, `@NotBlank`).

### Estado

To Review

### Severidad

Medium

---

# Análisis General

El análisis realizado evidencia una base funcional de código pero con oportunidades importantes de mejora relacionadas con mantenibilidad, robustez y pruebas automatizadas. Los problemas encontrados no representan vulnerabilidades críticas de seguridad, pero sí aumentan el riesgo de errores futuros y el costo de mantenimiento.

Los principales factores que afectan el resultado del Quality Gate son:

1. Baja cobertura de pruebas.
2. Presencia de Bugs clasificados como Major.
3. Complejidad ciclomática elevada.
4. Acumulación de deuda técnica por prácticas de desarrollo mejorables.

La utilización conjunta de SonarQube y JaCoCo permitió identificar estos problemas tempranamente sin necesidad de ejecutar la aplicación en producción.

---

# Evidencia del Dashboard

## Dashboard General

![Dashboard SonarQube](docs/sonar-dashboard.png)

## Bugs Detectados

![Detalle Bugs](docs/sonar-bugs.png)

## Code Smells

![Detalle Code Smells](docs/sonar-codesmells.png)

## Cobertura JaCoCo

![Cobertura JaCoCo](docs/jacoco-coverage.png)

---

# Conclusiones

1. SonarQube permitió detectar automáticamente defectos potenciales, problemas de mantenibilidad y oportunidades de refactorización.

2. La integración con JaCoCo proporcionó métricas cuantitativas sobre la cobertura de pruebas, evidenciando la necesidad de ampliar la suite de pruebas unitarias.

3. La mayoría de los hallazgos corresponden a Code Smells relacionados con buenas prácticas de desarrollo y diseño de software.

4. El uso de Quality Gates facilita la prevención de regresiones de calidad antes de integrar cambios a ramas principales.

5. El análisis estático constituye una práctica costo-efectiva para mejorar la calidad del software y reducir la deuda técnica desde etapas tempranas del desarrollo.

---

# Historial de Commits

## Commit 1

```text
feat: configurar proyecto Spring Boot y dependencias base
```

## Commit 2

```text
feat: implementar entidad, repositorio y servicio con problemas de calidad intencionales
```

## Commit 3

```text
docs: documentar análisis SonarQube y resultados de cobertura JaCoCo
```
