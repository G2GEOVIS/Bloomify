# Bloomify

Bloomify es una aplicación de escritorio para el cuidado de plantas, hecha en Java con JavaFX y PostgreSQL, donde cada usuario registra sus plantas, los sitios de su casa en los que las tiene y lleva el control de los riegos, abonos y podas. El administrador maneja la enciclopedia de especies, que se llena con los datos de la API de Trefle, y las cuentas de los usuarios.

Proyecto de la materia Ingeniería de Software (PUCE), trabajado con Scrum en tres sprints.

**Grupo:** Jóvenes en desesperación
**Docente:** Pablo Marcillo

| Rol | Integrante |
|---|---|
| Product Owner | Carlos Lozano |
| Scrum Master | Valentina Mosquera |
| Development Team | Danilo Andrade, Patrick Mora, Geovanny Morocho, Paula Reyes |

Tablero de Trello: https://trello.com/b/Khz7PUlx/bloomify

## Contenido del repositorio

| Carpeta | Qué tiene |
|---|---|
| `Ejecutable/v1.0` | Ejecutable del Sprint 1 (29/11 – 04/12). En esta versión solo se hizo el diseño, por lo que el .jar es la prueba de conexión con la API de Trefle que se ejecuta por consola. |
| `Ejecutable/v2.0` | Ejecutable del Sprint 2 (05/12 – 10/12), donde ya está la aplicación con el inicio de sesión, el menú Archivo, Ver y Ayuda, Mis plantas, Mis sitios, el calendario de cuidados, el historial y la enciclopedia. |
| `Ejecutable/v3.0` | Ejecutable del Sprint 3 (11/12 – 16/12) con las correcciones de la revisión: inicio de sesión en una ventana pequeña y sin menú, calendario para escoger las fechas, guías en cada pestaña y confirmación antes de eliminar. |
| `Documentos_Scrum/sprint_1`, `sprint_2`, `sprint_3` | Documentos del Scrum de cada sprint (P01 a P06) en Word y PDF. |
| `Documentos_Scrum/diagramas` | Diagrama conceptual de la base de datos en draw.io y en imagen. |
| `Documentos_Scrum/evidencias` | Capturas de cada versión del programa. |

## Cómo ejecutarlo

Se necesita tener instalado Java 21 o superior y PostgreSQL. Primero se copia el archivo `Ejecutable/config.properties.ejemplo` en la misma carpeta del .jar con el nombre `config.properties`, donde se pone la clave de PostgreSQL y el token de Trefle, ya que ese archivo no se sube al repositorio.

Después se crea la base de datos una sola vez abriendo una terminal en esa carpeta:

```
java -cp Bloomify_v3.0.jar bloomify.InstalarBD
```

Por último se abre la aplicación con doble clic en el .jar o con:

```
java -jar Bloomify_v3.0.jar
```

Para la versión 1.0 se ejecuta `java -jar Bloomify_v1.0.jar` y el resultado sale en la consola, ya que todavía no tenía pantallas.

Cuentas de prueba que crea el instalador: `admin@bloomify.com` / `admin123` (administrador) y `geovanny@bloomify.com` / `usuario123` (usuario).
