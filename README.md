# Tómbola de sorteos

Página para sortear entre quienes comentaron una publicación de Instagram o Facebook. Es un solo archivo, `index.html`, sin instalación: se abre en el navegador.

## Uso

1. En «Automático», conecta tus cuentas con un token de Meta y elige la publicación. También puedes pegar los comentarios o una lista de nombres.
2. Pon las reglas: texto obligatorio, menciones, personas excluidas y oportunidades por persona o por comentario.
3. Elige cuántos ganadores y suplentes quieres, y pulsa «Sortear».

Los participantes y los sorteos anteriores se guardan solo en tu navegador.

## Publicarla con GitHub Pages

En una cuenta gratuita, GitHub Pages necesita que el repositorio sea público. En «Settings», «Pages», elige «Deploy from a branch», la rama `main` y la carpeta `/ (root)`.

## Lectura automática

Usa la API Graph de Meta y solo lee cuentas propias: páginas de Facebook que administras y la cuenta profesional de Instagram vinculada a ellas. Cuenta los comentarios principales, no las respuestas ni los «Me gusta».

Permisos del token: `pages_show_list`, `pages_read_engagement`, `pages_read_user_content`, `instagram_basic`, `instagram_manage_comments` y, si la página está en un portafolio comercial, `business_management`.

El token se escribe en la página, solo se envía a Meta y no se guarda. Nunca lo pongas en este repositorio.

## Quién puede entrar

La página pide correo y contraseña con Firebase Authentication (proyecto `sorteo-molinos`). Las personas se agregan o se quitan en la consola de Firebase, en «Authentication», «Usuarios». El registro libre debe estar desactivado en «Configuración», «Acciones del usuario».

La configuración de Firebase que está en `index.html` no es secreta. El código de este repositorio es público.
