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
| `Ejecutable/v3.0` | Ejecutable del Sprint 3 (11/12 – 16/12) con las correcciones de la revisión: inicio de sesión en una ventana pequeña y sin menú, calendario para escoger las fechas, guías en cada pestaña y confirmación antes de eliminar. Además se agrega el menú Accesibilidad (tamaño de letra, alto contraste y lista de atajos del teclado), cada campo tiene un máximo de caracteres, todas las librerías del programa quedan juntas en la carpeta lib del proyecto y la enciclopedia trae las plantas más comunes de casa y huerto, que se buscan escribiendo su nombre en Mis plantas. |
| `Documentos_Scrum/sprint_1`, `sprint_2`, `sprint_3` | Documentos del Scrum de cada sprint (P01 a P06) en Word y PDF. |
| `Documentos_Scrum/documento_proyecto` | Documento del proyecto con los requisitos y los diagramas conceptual, de casos de uso, de clases, de secuencia y de paquetes, junto con la presentación final hecha en Canva. |

## Cómo ejecutarlo

Se necesita tener instalado Java 21 o superior y PostgreSQL. Cada carpeta de `Ejecutable` tiene un README con lo que trae esa versión. Se descarga el .jar de la versión que se quiera revisar y se abre con doble clic o desde una terminal con:

```
java -jar Bloomify_v3.0.jar
```
La primera vez que se abre en una computadora aparece la pantalla "Conectar con la base de datos", donde se escribe la clave de PostgreSQL (el servidor, el puerto y el usuario ya vienen llenos con localhost, 5432 y postgres). Después se pulsa "Conectar y preparar la base", por lo que el programa crea la base bloomify con sus tablas y datos de prueba, y si la base ya existía se mantienen sus datos. Esos datos se guardan en la carpeta Bloomify del usuario, así que desde la segunda vez se abre directo el inicio de sesión. El token de Trefle es opcional, ya que solo se usa para importar especies nuevas en la enciclopedia.

Para la versión 1.0 se ejecuta `java -jar Bloomify_v1.0.jar` desde una terminal y el resultado sale en la consola, ya que todavía no tenía pantallas. Si no encuentra el token de Trefle lo pide ahí mismo y lo guarda para la próxima vez.

En la versión 3.0 está el menú **Accesibilidad**, donde se agranda o achica la letra (Ctrl + + y Ctrl + -), se activa el alto contraste (Ctrl + Mayús + C) y se ve la lista de atajos del teclado (F2); además los botones tienen atajos con Alt. En Mis plantas se escribe parte del nombre de la planta (por ejemplo limón o tomate) para encontrarla, y si no se sabe cuál es se elige Otra planta (no sé cuál es).

Cuentas de prueba que crea el programa: `admin@bloomify.com` / `admin123` (administrador) y `geovanny@bloomify.com` / `usuario123` (usuario).
