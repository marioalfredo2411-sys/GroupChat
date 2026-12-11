# Chat Clásico

Chat con salas al estilo de los chats de los años 90 (mIRC, Windows 98). Se entra solo con un nombre o alias, sin cuentas ni contraseñas. Las conversaciones se guardan solas como JSON en una base de datos **Firebase Realtime Database** (gratuita), y varias personas se ven en tiempo real. La página se publica en GitHub Pages.

## Archivos

| Archivo | Para qué sirve |
|---|---|
| `index.html` | La aplicación (un solo archivo, sin dependencias). |
| `chats.json` | Datos de prueba (5 salas). Sirven para llenar una base vacía y para el modo demostración. |
| `firebase-rules.json` | Reglas de seguridad para pegar en Firebase. |
| `editor.html` | Editor de texto con guardado automático en GitHub (se abre con el icono de hoja del chat). |

## Por qué Firebase

GitHub Pages solo sirve archivos: una página publicada ahí no puede modificar `chats.json` en tu repositorio (haría falta una clave secreta con permisos sobre el repo, y cualquiera podría sacarla del código de la página). Firebase Realtime Database guarda los datos como un árbol JSON y acepta escrituras directas desde el navegador, así que cada mensaje enviado queda guardado sin que nadie suba ningún archivo.

## Cómo se guarda el JSON

En la base los datos están en tres ramas:

```text
salas/<sala>            { Sala, Creado_en, Activa, Ultima_actividad }
chats/<sala>/<clave>    { Usuario, Enviado_el, Mensaje }
presencia/<sala>/<id>   { Usuario, ts }      ← quién está conectado ahora
```

El botón **Descargar JSON** (o el comando `/descargar`) los une en un archivo `chats.json` con este formato:

```json
[
  {
    "Sala": "general",
    "Creado_en": "2026-11-24T08:00:00-05:00",
    "Activa": true,
    "Chat": [
      {
        "Usuario": "Ana",
        "Enviado_el": "2026-11-24T08:05:00-05:00",
        "Mensaje": "Buenos días a todos."
      }
    ]
  }
]
```

El JSON en vivo también se puede ver en el navegador, en `https://TU-BASE/salas.json` y `https://TU-BASE/chats.json` (puedes añadir `?print=pretty`). Los mensajes siempre se muestran ordenados por `Enviado_el`.

### Qué significa `Activa`

Una sala está **activa** cuando hay al menos una persona conectada en ella ahora mismo. Cada persona conectada avisa que sigue ahí cada 20 segundos; si pasan 90 segundos sin aviso (cerró la pestaña, se quedó sin internet, bloqueó el teléfono), deja de contar. La app guarda ese estado en `Activa` en cuanto cambia, y cualquier visitante lo corrige si queda desactualizado. En el lobby las salas activas salen primero, con un punto verde y el número de conectados.

## Configurar Firebase (unos 5 minutos, sin tarjeta)

1. Entra a <https://console.firebase.google.com>, crea un proyecto (puedes desactivar Google Analytics).
2. En **Compilación → Realtime Database**, pulsa **Crear base de datos**, elige una ubicación y empieza en **modo bloqueado**.
3. En la pestaña **Reglas**, borra lo que haya, pega el contenido de `firebase-rules.json` y pulsa **Publicar**.
4. En la pestaña **Datos** copia la URL de la base (parecida a `https://mi-chat-default-rtdb.firebaseio.com`).
5. Abre `index.html`, busca `const DB_URL = '';` y pega la URL entre las comillas. Sube el archivo al repositorio.
6. Abre tu sitio. En el lobby aparece **Cargar datos de prueba** (solo si la base está vacía): púlsalo para cargar las 5 salas de `chats.json`. Si no quieres datos de prueba, simplemente crea tu primera sala.

> No es una app de Firebase "registrada": solo se usa la dirección de la base, sin claves ni SDK.

## Publicar en GitHub Pages

1. Sube `index.html` y `chats.json` a la raíz del repositorio.
2. En **Settings → Pages**, elige **Deploy from a branch**, rama `main` y carpeta `/ (root)`.
3. En uno o dos minutos la app estará en `https://tu-usuario.github.io/tu-repo/`.

## Modo demostración

Mientras `DB_URL` esté vacío, la app funciona igual pero con una "base" local en el navegador, cargada desde `chats.json`. Sirve para ver cómo se comporta sin configurar nada. Los datos solo existen en ese navegador y se comparten entre pestañas del mismo navegador. Para probarlo en tu computador, no abras el archivo con doble clic (el navegador bloquea leer `chats.json`): usa un servidor local, por ejemplo `python3 -m http.server`.

## Uso

1. En el lobby, toca una sala o escribe un nombre para crear una nueva.
2. Escribe tu alias cuando la app te lo pida.
3. Para cambiar de sala, usa la lista del chat o **← Volver al lobby**.
4. Un enlace con `#nombre-de-sala` al final abre directamente esa sala.

| Comando | Qué hace |
|---|---|
| `/nick alias` | Cambia tu alias para los próximos mensajes |
| `/join sala` | Entra a otra sala (la crea si no existe) |
| `/lobby` | Vuelve al lobby |
| `/descargar` | Descarga el `chats.json` con las conversaciones actuales |
| `/ayuda` | Muestra los comandos |

Los nombres de sala se normalizan: minúsculas, sin tildes, y solo letras, números, `-` y `_` (máximo 30 caracteres).

## Editor de documentos (guardado automático en GitHub)

En la barra azul del chat hay un icono de **hoja de documento**: abre `editor.html` en una página nueva. Es un editor de texto simple (`.txt` o `.md`) que **guarda solo en tu repositorio de GitHub** unos 3 segundos después de dejar de escribir (y al cambiar de documento o de pestaña).

### Configuración (una sola vez por dispositivo)

GitHub solo deja escribir en un repositorio con un **token**, y ese token **no puede estar escrito en el código** (el repo es público y GitHub lo revocaría). Por eso el editor lo pide la primera vez y lo guarda únicamente en el navegador de ese dispositivo:

1. Entra a <https://github.com/settings/personal-access-tokens/new>.
2. En **Repository access** elige **Only select repositories** y marca este repositorio.
3. En **Permissions → Repository permissions** pon **Contents: Read and write**. Elige la caducidad que prefieras.
4. Copia el token (`github_pat_…`) y pégalo en la ventana de **Configuración** del editor. Usuario y repositorio se detectan solos desde la dirección de GitHub Pages.

### Cómo funciona

- Los documentos se guardan en la carpeta `documentos/` de la rama **`documentos`**, que se crea sola la primera vez. Así cada guardado automático no hace que GitHub Pages vuelva a publicar el sitio (tiene un límite de publicaciones por hora). Si prefieres otra rama o carpeta, cámbialas en Configuración.
- Cada guardado es un *commit* con el mensaje `Autoguardado: nombre.txt (fecha hora)`. Se agrupan los cambios: escribir sin parar produce un commit cada 30 segundos como máximo.
- Si el documento cambia en GitHub (otro dispositivo, otra persona) mientras lo editas, el editor **no pisa nada**: te avisa y puedes elegir entre guardar tu versión o cargar la de GitHub. Si no tienes cambios locales, carga solo la versión nueva al volver a la pestaña.
- Si falla el guardado (sin internet, token vencido), el texto sigue en pantalla, se muestra el motivo y reintenta solo cada 10 segundos.
- Si la configuración marca "No recordar", el token vive solo mientras la pestaña esté abierta.

### Qué debes saber

- **Si el repositorio es público, los documentos también lo son**: cualquiera puede leerlos en GitHub. Para documentos privados usa un repositorio privado (GitHub Pages gratuito exige público; el editor puede vivir en un repo privado aparte con otra URL).
- **Solo guarda quien tenga un token con permiso** sobre el repositorio. Quien abra `editor.html` sin token no puede guardar nada. Si varias personas deben escribir, cada una necesita su propio token (y ser colaboradora del repo).
- El token queda guardado en ese navegador: no lo uses en computadores compartidos (o desmarca "Recordar el token").
- Límite: documentos de hasta unos 900 KB.

## Seguridad y límites

- **El contenido es público.** Cualquiera con la dirección del sitio puede leer todas las conversaciones. No guardes información sensible.
- **Los mensajes no se pueden editar ni borrar desde la app**: las reglas solo permiten agregar. Para borrar algo, hazlo desde la consola de Firebase.
- **Cualquiera puede crear salas y escribir con cualquier alias**, y no hay protección contra spam. Para uso interno de un grupo es suficiente; para un sitio abierto al público conviene añadir autenticación.
- **Las fechas de los mensajes las pone el dispositivo de quien escribe.** Si el reloj de un teléfono está mal, su mensaje aparecerá en otra posición del orden.
- **Pestañas en segundo plano:** en el teléfono, si la pestaña queda oculta más de 90 segundos, la persona deja de contar como conectada hasta que vuelva.
- **Cuota gratuita de Firebase (plan Spark):** 1 GB de datos guardados y 10 GB de descarga al mes. La app solo pide mensajes nuevos, así que un chat pequeño queda muy por debajo.

## Personalización

Al inicio del script de `index.html`: `POLL_MS` (cada cuánto se actualiza), `BEAT_MS` y `PRESENCE_TTL` (presencia), `HISTORY` (mensajes cargados al abrir una sala). Los colores y tipografías están en las variables CSS de `:root`.

## Si prefieres que el JSON viva dentro del repositorio

Es posible, pero requiere un pequeño servicio intermedio (por ejemplo un Cloudflare Worker) que guarde el token de GitHub en secreto y haga el `commit` de cada mensaje. Además, GitHub Pages tarda un minuto en republicar tras cada cambio, así que no sería en tiempo real.

## Token

github_pat_11BXZ3CWI0P0B1SZkFJDVB_
Hnag3vL2ycxHvZTYqqhOJKZrPO1Ry2U2zk1pmXStJIEJWSUEP2BAKs4qmP2
