# Versión 3.0 – Sprint 3 (11/12/2026 – 16/12/2026)

En la versión 3.0 se corrigió lo que salió en la revisión del Sprint 2. El inicio de sesión ahora se abre en una ventana pequeña y sin la barra de menú, las fechas se escogen en un calendario que no deja elegir días futuros, cada pestaña tiene un recuadro con los pasos a seguir, los botones de editar y eliminar se activan solo cuando hay algo seleccionado y antes de eliminar se pide confirmación.

Además se agregó lo que pidió el cliente:

- **Menú Accesibilidad:** tamaño de letra normal, grande y muy grande (Ctrl + +, Ctrl + - y Ctrl + 0 para volver a la normal), alto contraste (Ctrl + Mayús + C) y la lista de atajos del teclado (F2). Los menús y los botones principales tienen atajos con Alt.
- **Máximo de caracteres** en cada campo, igual al tamaño de su columna en la base de datos.
- **Librerías juntas en la carpeta lib** del proyecto.
- **Plantas comunes** de casa y huerto en la enciclopedia, donde en Mis plantas se busca la planta escribiendo su nombre (por ejemplo limón o tomate) y, si no se sabe cuál es, se elige *Otra planta (no sé cuál es)*.
- **Pantalla de conexión con PostgreSQL**, por lo que la primera vez que se abre en una computadora se escribe la clave de PostgreSQL y el programa crea la base solo.

**Cómo ejecutarlo:** con doble clic o con `java -jar Bloomify_v3.0.jar`. Se necesita Java 21 y PostgreSQL. Si ya se tenía la base de la versión 2.0 con datos, se mantienen y el programa la actualiza sin borrar nada.

Cuentas de prueba: `admin@bloomify.com` / `admin123` (administrador) y `geovanny@bloomify.com` / `usuario123` (usuario).

Las tareas de este sprint están en `Documentos_Scrum/sprint_3/P04_sprint_backlog_s3` y en la lista *Sprint 3 · Terminado* del Trello.
