# Bloomify

Bloomify es una aplicación de escritorio para el cuidado de plantas, hecha en Java con JavaFX y una base de datos en Oracle (PostgreSQL hasta la versión 3.0), donde cada usuario registra sus plantas, los sitios de su casa en los que las tiene y lleva el control de los riegos, abonos y podas. El administrador maneja la enciclopedia de especies, que se llena con los datos de la API de Trefle, y las cuentas de los usuarios.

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
| `Ejecutable/v4.0` | Versión final pedida por el cliente: la base pasa a Oracle con PL/SQL, se agrega el menú Accesibilidad (tamaño de letra, alto contraste y lista de atajos del teclado) y todas las librerías del programa quedan juntas en la carpeta lib del proyecto. |
| `Documentos_Scrum/sprint_1`, `sprint_2`, `sprint_3` | Documentos del Scrum de cada sprint (P01 a P06) en Word y PDF. |

## Cómo ejecutar la versión 4.0 (Oracle)

Se necesita Java 21 o superior y un Oracle 19c o superior, que en nuestro caso está en la máquina virtual de la materia (servidor 192.168.100.20, puerto 1521, servicio orcl). Primero se crea una sola vez el usuario dueño de la base, para lo cual se abre SQL Developer con la conexión de SYSTEM y se ejecuta:

```sql
ALTER SESSION SET "_ORACLE_SCRIPT"=TRUE;
CREATE USER bloomify IDENTIFIED BY Bloomify2026
    DEFAULT TABLESPACE DATOS
    QUOTA UNLIMITED ON DATOS
    QUOTA UNLIMITED ON INDICES;
GRANT CONNECT, RESOURCE TO bloomify;
GRANT CREATE VIEW TO bloomify;
```

Después se abre `Bloomify_v4.0.jar` con doble clic o con `java -jar Bloomify_v4.0.jar`. La primera vez aparece la pantalla "Conectar con la base de datos", donde ya vienen llenos el servidor, el puerto, el servicio y el usuario BLOOMIFY, por lo que solo se escribe la clave del usuario y se pulsa "Conectar y preparar la base". Con eso el programa crea las 17 tablas, los procedimientos, las funciones, los disparadores, las vistas y los datos de prueba, y si las tablas ya existían se mantienen sus datos. Esos datos se guardan en la carpeta Bloomify del usuario, así que desde la segunda vez se abre directo el inicio de sesión. El token de Trefle es opcional, ya que solo se usa para importar especies nuevas en la enciclopedia.

En la ventana principal está el menú **Accesibilidad**, donde se agranda o achica la letra (Ctrl + + y Ctrl + -), se activa el alto contraste (Ctrl + Mayús + C) y se ve la lista de atajos del teclado (F2).

## Cómo ejecutar las versiones 1.0 a 3.0 (PostgreSQL)

Se necesita tener instalado Java 21 o superior y PostgreSQL. Se descarga el .jar de la versión que se quiera revisar y se abre con doble clic o desde una terminal con:

```
java -jar Bloomify_v3.0.jar
```
La primera vez que se abre en una computadora aparece la pantalla "Conectar con la base de datos", donde se escribe la clave de PostgreSQL (el servidor, el puerto y el usuario ya vienen llenos con localhost, 5432 y postgres). Después se pulsa "Conectar y preparar la base", por lo que el programa crea la base bloomify con sus tablas y datos de prueba, y si la base ya existía se mantienen sus datos. Esos datos se guardan en la carpeta Bloomify del usuario, así que desde la segunda vez se abre directo el inicio de sesión. El token de Trefle es opcional, ya que solo se usa para importar especies nuevas en la enciclopedia.

Para la versión 1.0 se ejecuta `java -jar Bloomify_v1.0.jar` desde una terminal y el resultado sale en la consola, ya que todavía no tenía pantallas. Si no encuentra el token de Trefle lo pide ahí mismo y lo guarda para la próxima vez.

Cuentas de prueba que crea el programa: `admin@bloomify.com` / `admin123` (administrador) y `geovanny@bloomify.com` / `usuario123` (usuario).
