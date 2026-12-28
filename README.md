# Ruleta Molicom

Página de Miromina y Molinos & Cía. para sortear entre quienes comentaron una publicación de Instagram o Facebook. No necesita instalación: se abre en el navegador.

## Dos empresas

Hay una sola entrada: después de iniciar sesión se elige la empresa.

- `index.html`: inicio de sesión, elección de empresa y sorteos de Miromina (`#sorteo`, `#instagram`, `#facebook`, `#datos`).
- `molinos/index.html`: sorteos de Molinos & Cía.

Al recargar cualquiera de las páginas se vuelve a la elección de empresa. La sesión y las listas se conservan.

Las dos usan las mismas cuentas de acceso. La lista de participantes, la conexión con Meta (`conexion/meta` y `conexion/molinos`) y el historial (`sorteos` y `sorteos_molinos`) van por separado. Son archivos independientes: un arreglo en uno hay que copiarlo al otro.

## Uso

1. En «Conexión e historial», conecta las cuentas con Meta. Se hace una vez si guardas la conexión.
2. En «Sorteo», elige encima de «Cargar participantes»: «Solo sorteo» (nombres o números, sin red social), Instagram o Facebook. Cada una tiene su propia lista y sus propias reglas.
3. En «Automático», elige la publicación. También puedes pegar los comentarios o una lista de nombres. Si Facebook no entrega los nombres, abre el comentario ganador con su enlace y escribe el nombre en el resultado. Con «Total» escribes un número, por ejemplo 70, y participan los números del 1 al 70.
4. Escribe el nombre y el premio del sorteo, si quieres que aparezcan en el resultado. Pon las reglas: texto obligatorio, menciones, personas excluidas y oportunidades por persona o por comentario.
5. Elige cuántos ganadores y suplentes quieres, y pulsa «Sortear».
6. «Pantalla para transmitir» muestra solo el logo, la tómbola, el resultado y un reloj con la fecha y la hora de Perú. «Imagen para publicar» crea una imagen vertical de 1080 x 1920 con el resultado.

Los participantes se guardan solo en tu navegador. Los resultados se guardan también en Firestore y se ven en «Conexión e historial».

## Publicación

Cada cambio en `main` se publica solo en https://sorteos-molicom.web.app (Firebase Hosting, proyecto `sorteo-molinos`) con `.github/workflows/publicar.yml`. GitHub entra a Google con un permiso temporal que solo vale para la rama `main` de este repositorio; no hay claves guardadas.

GitHub Pages también la publica en https://timore01.github.io/sorteos-molicom/.

## Lectura automática

Usa la API Graph de Meta y solo lee cuentas propias: páginas de Facebook que administras y la cuenta profesional de Instagram vinculada a ellas. Cuenta los comentarios principales, no las respuestas ni los «Me gusta».

Permisos del token: `pages_show_list`, `pages_read_engagement`, `pages_read_user_content`, `instagram_basic`, `instagram_manage_comments` y, si la página está en un portafolio comercial, `business_management`.

El token se escribe en la página y solo se envía a Meta. Si se elige guardar la conexión, las claves de página quedan en Firestore, accesibles para toda persona con cuenta. Nunca pongas un token en este repositorio.

## Quién puede entrar

La página pide correo y contraseña con Firebase Authentication (proyecto `sorteo-molinos`). Las personas se agregan o se quitan en la consola de Firebase, en «Authentication», «Usuarios». El registro libre debe estar desactivado en «Configuración», «Acciones del usuario».

La configuración de Firebase que está en `index.html` no es secreta. El código de este repositorio es público.

Las reglas de Firestore están en `firestore.rules` y se publican en la consola de Firebase. Dependen de que el registro libre esté cerrado.
