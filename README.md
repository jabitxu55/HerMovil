# Her — Manual de usuario

**Tu asistente de IA en el móvil, con herramientas para el día a día**

**Versión:** 0.1 · **Fecha:** 31 de diciembre de 2026 · **Estado:** Fase de pruebas (beta) · **Autor:** Proyecto Her · jabi

> **Aviso de versión en pruebas.** Esta versión de Her es una versión de prueba (APK de depuración). Algunas funciones —YouTube, Correo, Agenda, Skills, Proyectos y Carpeta— están marcadas como **Beta** y pueden fallar o cambiar en próximas versiones. No uses la app con información importante sin tener copia de seguridad. Las claves API y los datos que introduzcas se guardan solo en el almacenamiento privado de la app en tu teléfono.

---

## Índice

1. [Introducción](#1-introducción)
2. [Requisitos e instalación](#2-requisitos-e-instalación)
3. [Primeros pasos](#3-primeros-pasos)
4. [La interfaz](#4-la-interfaz)
5. [Guía de funciones](#5-guía-de-funciones)
6. [Flujos de trabajo comunes](#6-flujos-de-trabajo-comunes)
7. [Atajos y configuración](#7-atajos-y-configuración)
8. [Funciones en pruebas y limitaciones](#8-funciones-en-pruebas-y-limitaciones)
9. [Solución de problemas (FAQ)](#9-solución-de-problemas-faq)
10. [Glosario e historial](#10-glosario-e-historial)

---

## 1. Introducción

**Her** es una aplicación para Android que reúne en un solo lugar un chat con inteligencia artificial y varias herramientas prácticas: redactar o mejorar textos, traducir, trabajar con archivos PDF, descargar vídeos o audio de YouTube (Beta), enviar correo (Beta), crear eventos de agenda (Beta) y gestionar skills o instrucciones para la IA (Beta).

El chat permite elegir entre varios proveedores de IA (OpenRouter, Groq, Gemini, Claude y DeepSeek) usando tus propias claves API. Puedes adjuntar archivos (imágenes, PDF, texto) para que la IA los lea, y las respuestas con código o documentos se pueden abrir en un panel con vista previa y guardar.

**A quién va dirigido:** a cualquier persona con un teléfono Android que quiera usar un asistente de IA y utilidades básicas sin depender de muchas aplicaciones distintas. No hace falta saber programar, pero sí necesitas una clave API de al menos un proveedor de IA para usar el chat y las herramientas de redacción/traducción.

**Qué queda fuera:** esta APK no incluye OCR (no extrae texto de PDF escaneados), no convierte PDF a Word ni a JPG, no permite automatizar correo o agenda desde la IA y no da a la IA acceso libre al almacenamiento del teléfono.

---

## 2. Requisitos e instalación

### Requisitos del sistema

- **Sistema operativo:** Android 7.0 (API 24) o superior.
- **Arquitectura:** `arm64-v8a` o `x86_64` (la mayoría de teléfonos actuales).
- **Permisos:** solo acceso a Internet. Her no pide acceso a tus contactos, cámara, micrófono ni almacenamiento.
- **Dependencias:** conexión a Internet y una clave API de uno de los proveedores admitidos (OpenRouter, Groq, Gemini, Claude o DeepSeek).
- **Archivo de instalación:** `instalador_her.apk`.[⬇ Descargar la app (APK)](https://github.com/jabitxu55/HerMovil/releases/download/untagged-92a6f66dbad671b1bd78/instalador_her.apk)
- todas las versiones [Ir al enlace](https://github.com/jabitxu55/HerMovil/releases)


### Instalación

1. Copia el archivo `instalador_her.apk` a tu teléfono (por cable, descarga o mensajería).
2. Abre el archivo desde el gestor de archivos del teléfono. Si Android te avisa de que no se permiten instalaciones de orígenes desconocidos, activa el permiso para esa aplicación cuando te lo pida.
3. Pulsa **Instalar** y espera a que termine. Si el sistema muestra un aviso de que es una app de depuración o desconocida, elige continuar.
4. Pulsa **Abrir** para iniciar Her.

### Cómo iniciar y dónde se guardan los datos

Abre Her desde el cajón de aplicaciones. La primera vez, Her te pedirá la clave API si no hay ninguna guardada.

**Datos de la app:** los chats, proyectos, ajustes, claves API, contactos y configuración de correo se guardan en el almacenamiento privado de la aplicación. Las claves API se guardan cifradas y no se vuelven a mostrar completas en pantalla.

**Archivos generados:** los PDF, audios, vídeos o documentos que crees con las herramientas se guardan en la carpeta `Descargas/Her` del teléfono (Android 10 o superior). Si ya existe un archivo con el mismo nombre, se añade `-2`, `-3`, etc.

**Desinstalación:** desinstala Her como cualquier otra app. Se borrarán los chats, las claves y la configuración. Los archivos guardados en `Descargas/Her` no se borran; elimínalos manualmente si lo deseas. Haz una copia de seguridad de lo que te interese antes de desinstalar.

---

## 3. Primeros pasos

Sigue estos pasos para tener Her funcionando en pocos minutos:

1. Abre Her. Si es la primera vez, se abrirá automáticamente la pantalla **Claves API**.
2. Consigue una clave API de un proveedor (por ejemplo, OpenRouter, que además admite imágenes adjuntas) y pégala en el campo correspondiente. Pulsa **Guardar**.
3. Vuelve al chat con el botón de volver o cerrando la ventana. Verás la pantalla inicial con el título «Nuevo chat» y el cuadro de texto.
4. Escribe un mensaje, elige proveedor y modelo si quieres, y pulsa **Enviar**. La respuesta aparecerá en el hilo.

<p align="center">
  <img src="imagenes/chat%20ia.jpeg" alt="Pantalla inicial de Her" width="420">
  <br>
  <em>Figura 1. Pantalla inicial de Her.</em>
</p>

**Consejo:** si usas Groq, ten en cuenta que su plan gratuito admite menos texto por archivo adjunto (16 000 caracteres frente a 60 000 en el resto de proveedores).

---

## 4. La interfaz

<p align="center">
  <img src="imagenes/color%20oscuro.jpeg" alt="Ventana principal de Her en tema oscuro" width="420">
  <br>
  <em>Figura 2. Pantalla principal y sus zonas.</em>
</p>

La pantalla de Her se organiza así:

1. **Barra superior:** a la izquierda, el botón `☰` para mostrar u ocultar el menú lateral; en el centro, el título del chat actual; a la derecha, información de memoria.
2. **Menú lateral:** proyectos, chats, búsqueda, tema y accesos a Claves API, Skills, Herramientas, Correo, Agenda y Carpeta (ver más abajo).
3. **Zona central:** el hilo de la conversación, con tus mensajes a la derecha y las respuestas de la IA a la izquierda.
4. **Cuadro de texto inferior:** escribe aquí tu mensaje. Debajo o alrededor están los botones de adjuntar, más opciones (`⋯`), Skills, selector de proveedor, selector de modelo y el botón `Enviar`/`Detener`.
5. **Contador de tokens:** en la esquina inferior derecha, muestra «quedan X de Y» y una barra de consumo.

### 4.1 El menú lateral

En el móvil el menú lateral tiene **tres estados**: barra de iconos estrecha, menú completo superpuesto y oculto. Pulsa `☰` para ir pasando de uno a otro. También puedes cerrar el menú tocando fuera de él o deslizando el botón Atrás de Android.

El menú contiene, de arriba a abajo:

- **Proyectos** con botón `+` para crear uno nuevo.
- **Ins de proyecto:** instrucciones que se aplican a todo el proyecto seleccionado.
- **Skills:** gestión de skills de la IA (Beta).
- **Claves API:** configura tus claves de OpenRouter, Groq, Gemini, Claude y DeepSeek.
- **Herramientas:** acceso a las utilidades (Redactar, Traducir, PDF, YouTube y configuración de correo).
- **Correo:** redactar y enviar correos (Beta).
- **Agenda:** crear eventos y avisos (Beta).
- **Carpeta:** carpeta de trabajo de la IA (Beta).
- **Buscar chats:** campo para filtrar tus conversaciones.
- **Chats** con botón `+` para iniciar una conversación nueva.
- **Tema:** elige *Claro* u *Oscuro* (por defecto, Oscuro).

<p align="center">
  <img src="imagenes/menu%20principal.jpeg" alt="Menú lateral de Her" width="420">
  <br>
  <em>Figura 3. Menú lateral de Her.</em>
</p>

### 4.2 El botón Atrás de Android

El botón físico o gestual de Atrás cierra en este orden lo que esté abierto: primero un diálogo, después una herramienta o pantalla interna, luego el panel de documento y, por último, el menú lateral. Si no hay nada abierto, Atrás actúa sobre la app como es habitual.

---

## 5. Guía de funciones

### 5.1 Conversar con la IA

**Para qué sirve:** mantener una conversación con un modelo de IA y obtener respuestas en formato Markdown, con listas, tablas, negritas y bloques de código.

**Cómo se accede:** es la pantalla principal de la app. Para empezar un chat nuevo pulsa `+` junto a «Chats» en el menú lateral.

1. Escribe tu mensaje en el cuadro de texto («Escribe un mensaje…»).
2. Opcionalmente, elige proveedor y modelo en los selectores de la fila inferior.
3. Pulsa **Enviar**. Mientras la IA responde, el botón cambia a **Detener**; púlsalo si quieres interrumpir la respuesta.
4. Cuando termine, aparecerán bajo la respuesta los botones **Regenerar**, **Copiar** y el nombre del modelo usado.
5. Para editar un mensaje tuyo anterior, usa la opción de editar del mensaje y vuelve a enviarlo.

**Resultado:** la respuesta queda en el hilo del chat actual y se guarda en el historial.

**Límites:** el historial que se envía al modelo se recorta a los últimos 40 mensajes. El contador de tokens de la esquina inferior derecha muestra «quedan X de Y»; por defecto el límite es de 100 000 tokens. Al llegar al 80 % aparece un aviso. Pulsa el contador para cambiar el límite (mínimo 1000) o pulsar **Poner a cero**. Si agotas el límite, amplíalo o reinicia el contador.

> 📷 **Captura pendiente** — `imagenes/04-chat.png`
> Hilo de conversación con una respuesta de la IA y los botones Regenerar y Copiar visibles.
>
> *Figura 4. Conversación con la IA.*

<!-- Cuando tengas la captura, sustituye el blockquote de encima por:
<img src="imagenes/04-chat.png" alt="Conversación en Her" width="420"> -->

### 5.2 Respuestas con código: panel de documento

**Para qué sirve:** ver, copiar y guardar el contenido de un bloque de código o de un documento HTML/SVG que aparezca en una respuesta.

**Cómo se accede:** los bloques de código de las respuestas muestran un botón **Abrir**.

1. Pulsa **Abrir** en el bloque de código que quieras revisar.
2. En el panel que se abre, usa **Código** para ver el texto y **Vista previa** para renderizar HTML o SVG.
3. Pulsa **📋** para copiar todo el código, o **Guardar** para conservarlo.
4. Pulsa **Cerrar** o el botón Atrás de Android para volver al chat.

**Resultado:** puedes leer el código cómodamente a pantalla completa o guardar el documento generado para abrirlo en otra app.

> 📷 **Captura pendiente** — `imagenes/20-panel-documento.png`
> Panel de documento abierto con la barra Código / Vista previa / 📋 / Guardar / Cerrar.
>
> *Figura 5. Panel de código y documentos.*

<!-- Cuando tengas la captura, sustituye el blockquote de encima por:
<img src="imagenes/20-panel-documento.png" alt="Panel de documento con vista previa" width="420"> -->

### 5.3 Proveedores y claves API

**Para qué sirve:** guardar tus claves para que Her pueda hablar con los proveedores de IA.

**Cómo se accede:** menú lateral → **Claves API**. Si no hay ninguna clave guardada, se abre automáticamente al iniciar la app.

1. Pega tu clave en el campo del proveedor que quieras usar (OpenRouter, Groq, Gemini, Claude o DeepSeek). La pantalla incluye un enlace al sitio de cada proveedor para obtenerla.
2. Pulsa **Guardar**. Las claves se almacenan en el almacenamiento privado de la app y no se vuelven a mostrar completas.
3. Si quieres eliminar todas las claves, usa **Borrar todas las claves API**.

**Resultado:** el proveedor queda disponible en el selector del chat y en las herramientas de IA.

**Notas:** las imágenes adjuntas solo se pueden analizar con **OpenRouter**. Para las herramientas Redactar y Traducir basta con tener al menos un proveedor configurado.

<p align="center">
  <img src="imagenes/api%20keys.jpeg" alt="Pantalla de claves API" width="420">
  <br>
  <em>Figura 6. Configuración de claves API.</em>
</p>

### 5.4 Proyectos e instrucciones de proyecto · **Beta**

**Para qué sirve:** agrupar chats bajo un proyecto y dar a la IA instrucciones generales que se aplican a todas las conversaciones de ese proyecto.

**Cómo se accede:** menú lateral → **Proyectos** (botón `+`) y **Ins de proyecto**.

1. Pulsa `+` junto a «Proyectos» y escribe un nombre. El proyecto se crea y queda seleccionado.
2. Pulsa **Ins de proyecto** y escribe las instrucciones que quieras aplicar (por ejemplo, tono o contexto). Pulsa **Guardar**.
3. Los chats que crees mientras el proyecto esté seleccionado pertenecen a ese proyecto. Puedes renombrar proyectos y chats desde sus opciones.

**Resultado:** las conversaciones del proyecto usan sus instrucciones y aparecen agrupadas en el menú lateral.

<p align="center">
  <img src="imagenes/crear%20proyecto.jpeg" alt="Diálogo para crear un proyecto" width="420">
  <br>
  <img src="imagenes/instriciones%20de%20proyecto.jpeg" alt="Pantalla de instrucciones del proyecto" width="420">
  <br>
  <em>Figura 7. Crear un proyecto e instrucciones del proyecto.</em>
</p>

### 5.5 Adjuntar archivos al chat

**Para qué sirve:** enviar a la IA archivos para que los lea o analice: imágenes, PDF y archivos de texto.

**Cómo se accede:** botón de clip en el cuadro de texto.

1. Pulsa el botón de adjuntar (icono de clip) y elige uno o varios archivos.
2. Comprueba que aparecen como adjuntos encima del cuadro de texto.
3. Escribe tu pregunta y pulsa **Enviar**.

**Resultado:** la IA recibe el contenido del archivo y responde según lo leído.

**Límites y notas:** máximo 8 MB por archivo; hasta 60 000 caracteres de texto por archivo (16 000 con Groq). Las imágenes solo se entienden con OpenRouter. Los PDF deben contener texto: no hay OCR, así que un PDF escaneado como imagen no se puede leer. Los archivos deben adjuntarse al mensaje; Her no lee por su cuenta los archivos de una carpeta.

> 📷 **Captura pendiente** — `imagenes/07-adjuntos.png`
> Cuadro de texto con un archivo adjunto listo para enviar. Usa archivos de ejemplo sin datos personales.
>
> *Figura 8. Archivo adjunto en el chat.*

<!-- Cuando tengas la captura, sustituye el blockquote de encima por:
<img src="imagenes/07-adjuntos.png" alt="Archivos adjuntos en el chat" width="420"> -->

### 5.6 Panel de herramientas

**Para qué sirve:** acceder a las utilidades de Her desde un único menú.

**Cómo se accede:** menú lateral → **Herramientas**.

El panel lista las siguientes herramientas (cada una se explica en su sección):

- Redactar o mejorar
- Traducir
- Unir PDF
- Extraer páginas
- Imágenes a PDF
- YouTube (Beta)
- Configuración de cuenta de correo (Beta)

**Resultado:** se abre la herramienta elegida; el botón Atrás o **Volver** te devuelve al chat.

<p align="center">
  <img src="imagenes/herramientas.jpeg" alt="Panel de herramientas de Her" width="420">
  <br>
  <em>Figura 9. Panel de herramientas.</em>
</p>

### 5.7 Redactar o mejorar

**Para qué sirve:** mejorar un texto, convertirlo en correo formal, mensaje informal, resumen o corregir su ortografía.

**Cómo se accede:** Herramientas → **Redactar o mejorar**.

1. Elige el tipo de tarea en el desplegable: *Mejorar*, *Correo formal*, *Mensaje informal*, *Resumir* o *Corregir ortografía*.
2. Pega o escribe el texto en el campo superior.
3. Pulsa **Hacer** y espera el resultado.
4. Pulsa **Copiar resultado** para llevarlo al portapapeles.

**Resultado:** el texto transformado aparece en el campo inferior, listo para copiar.

**Nota:** necesita al menos un proveedor con clave API configurada.

> 📷 **Captura pendiente** — `imagenes/09-redactar.png`
> Herramienta Redactar o mejorar con un resultado de ejemplo.
>
> *Figura 10. Herramienta Redactar o mejorar.*

<!-- Cuando tengas la captura, sustituye el blockquote de encima por:
<img src="imagenes/09-redactar.png" alt="Herramienta Redactar o mejorar" width="420"> -->

### 5.8 Traducir

**Para qué sirve:** traducir un texto entre español, euskera, inglés, francés, alemán, italiano, portugués, catalán y gallego.

**Cómo se accede:** Herramientas → **Traducir**.

1. Elige el idioma de destino en el desplegable.
2. Pega o escribe el texto que quieras traducir.
3. Pulsa **Hacer**.
4. Pulsa **Copiar resultado** para copiar la traducción.

**Resultado:** la traducción aparece en el campo inferior.

**Nota:** necesita al menos un proveedor con clave API configurada.

> 📷 **Captura pendiente** — `imagenes/10-traducir.png`
> Herramienta Traducir con un texto y su traducción de ejemplo.
>
> *Figura 11. Herramienta Traducir.*

<!-- Cuando tengas la captura, sustituye el blockquote de encima por:
<img src="imagenes/10-traducir.png" alt="Herramienta Traducir" width="420"> -->

### 5.9 Unir PDF

**Para qué sirve:** combinar dos o más archivos PDF en uno solo.

**Cómo se accede:** Herramientas → **Unir PDF**.

1. Pulsa **Elegir PDF…** y selecciona al menos dos archivos PDF.
2. Revisa la lista de archivos y su orden.
3. Pulsa **Unir**.

**Resultado:** se crea el PDF combinado en `Descargas/Her`. Her muestra un mensaje con la ruta y un botón **Abrir carpeta**.

**Límites:** cada archivo puede tener como máximo 25 MB. No se admiten PDF protegidos con contraseña.

> 📷 **Captura pendiente** — `imagenes/11-pdf-unir.png`
> Herramienta Unir PDF con varios archivos seleccionados.
>
> *Figura 12. Herramienta Unir PDF.*

<!-- Cuando tengas la captura, sustituye el blockquote de encima por:
<img src="imagenes/11-pdf-unir.png" alt="Herramienta Unir PDF" width="420"> -->

### 5.10 Extraer páginas de un PDF

**Para qué sirve:** crear un PDF nuevo con solo las páginas que elijas de otro PDF.

**Cómo se accede:** Herramientas → **Extraer páginas**.

1. Pulsa **Elegir PDF…** y selecciona el archivo de origen.
2. Escribe las páginas en el campo indicado, por ejemplo `1-3,5,8-`. Un guion al final indica «hasta la última página».
3. Pulsa **Extraer**.

**Resultado:** el PDF resultante se guarda en `Descargas/Her` y puedes abrir su carpeta desde el mensaje de confirmación.

**Límites:** archivo de hasta 25 MB y sin contraseña.

> 📷 **Captura pendiente** — `imagenes/12-pdf-extraer.png`
> Herramienta Extraer páginas con un PDF elegido y un rango escrito.
>
> *Figura 13. Herramienta Extraer páginas.*

<!-- Cuando tengas la captura, sustituye el blockquote de encima por:
<img src="imagenes/12-pdf-extraer.png" alt="Herramienta Extraer páginas" width="420"> -->

### 5.11 Imágenes a PDF

**Para qué sirve:** convertir una o varias imágenes en un único documento PDF.

**Cómo se accede:** Herramientas → **Imágenes a PDF**.

1. Pulsa el selector y elige una o varias imágenes.
2. Pulsa **Crear PDF**.

**Resultado:** se genera un PDF con las imágenes elegidas en `Descargas/Her`.

> 📷 **Captura pendiente** — `imagenes/13-pdf-imagenes.png`
> Herramienta Imágenes a PDF con varias imágenes seleccionadas.
>
> *Figura 14. Herramienta Imágenes a PDF.*

<!-- Cuando tengas la captura, sustituye el blockquote de encima por:
<img src="imagenes/13-pdf-imagenes.png" alt="Herramienta Imágenes a PDF" width="420"> -->

### 5.12 YouTube · **Beta**

**Para qué sirve:** descargar vídeo o solo el audio (M4A) de un vídeo de YouTube.

**Cómo se accede:** Herramientas → **YouTube**.

1. Pega el enlace del vídeo en el campo de texto.
2. Pulsa **Comprobar enlace** para ver el título y la duración.
3. Elige el tipo: **Vídeo (MP4)** o **Solo audio (música)**, y la calidad disponible (La mejor, 1080p, 720p, 480p o 360p).
4. Pulsa **Descargar**. Puedes interrumpir con **Detener**.

**Resultado:** el archivo se guarda en `Descargas/Her`.

**Notas y límites:** se descarga un vídeo cada vez; no se admiten listas de reproducción, canales ni directos. Esta APK no incluye ffmpeg, así que el audio se guarda en M4A y el vídeo solo se puede bajar con audio hasta aproximadamente 720p. Los vídeos protegidos con DRM no se pueden descargar: prueba con otro vídeo o con «Solo audio». Si YouTube pide verificación (error 403 o comprobación de bot), abre *Cookies*, pulsa **Elegir cookies.txt…** y selecciona un archivo `cookies.txt` exportado desde un navegador del PC. Descarga solo contenido propio o con permiso.

> 📷 **Captura pendiente** — `imagenes/14-youtube.png`
> Herramienta YouTube con un enlace comprobado y las opciones de formato/calidad visibles.
>
> *Figura 15. Herramienta YouTube.*

<!-- Cuando tengas la captura, sustituye el blockquote de encima por:
<img src="imagenes/14-youtube.png" alt="Herramienta YouTube" width="420"> -->

### 5.13 Configuración de cuenta de correo · **Beta**

**Para qué sirve:** indicar el servidor SMTP y la cuenta desde la que Her enviará correos y avisos de agenda.

**Cómo se accede:** Herramientas → **Configuración de cuenta de correo**.

1. Escribe el servidor SMTP y el puerto. Por defecto: `smtp.gmail.com` y `465` (SSL).
2. Escribe tu dirección de correo y la contraseña de aplicación (en Gmail, una contraseña de 16 caracteres que genera tu cuenta; los espacios se eliminan solos).
3. Opcionalmente, indica un remitente y un destino por defecto.
4. Pulsa **Guardar**. Para eliminar la configuración, pulsa **Borrar datos de configuración**.

**Resultado:** la configuración queda guardada y disponible para las pantallas de Correo y Agenda.

> 📷 **Captura pendiente** — `imagenes/15-correo-config.png`
> Pantalla Configuración de cuenta de correo con los campos rellenos. **No muestres direcciones ni contraseñas reales.**
>
> *Figura 16. Configuración de la cuenta de correo.*

<!-- Cuando tengas la captura, sustituye el blockquote de encima por:
<img src="imagenes/15-correo-config.png" alt="Configuración de correo" width="420"> -->

### 5.14 Correo · **Beta**

**Para qué sirve:** redactar y enviar un correo con destinatario, CC, asunto, mensaje y archivos adjuntos.

**Cómo se accede:** menú lateral → **Correo**.

1. Escribe el destinatario en **Para** y, si quieres, copia en **CC**.
2. Escribe el **Asunto** y el mensaje.
3. Adjunta archivos si lo necesitas (el total no puede superar 24 MB).
4. Pulsa **Enviar**. También puedes guardar contactos con nombre y correo para reutilizarlos.

**Resultado:** el correo se envía a través de la cuenta configurada.

**Nota:** requiere haber guardado antes la configuración de correo. Si falla el envío, comprueba servidor, puerto, usuario y contraseña de aplicación.

<p align="center">
  <img src="imagenes/correo.jpeg" alt="Pantalla para enviar correo" width="420">
  <br>
  <em>Figura 17. Redactar y enviar correo.</em>
</p>

### 5.15 Agenda · **Beta**

**Para qué sirve:** crear un evento con título, fecha y hora, lugar, notas y avisos, y guardarlo o compartirlo.

**Cómo se accede:** menú lateral → **Agenda**.

1. Rellena **Título del evento**, **Inicio** y **Fin**.
2. Opcionalmente añade **Lugar**, **Notas** y los **Avisos en minutos** (por defecto 15; puedes poner varios separados por comas, por ejemplo `15, 60`).
3. Indica un destinatario para el aviso si quieres que se envíe por correo.
4. Pulsa una de las acciones: **Guardar .ics**, **Enviar por correo**, **Abrir en Google Calendar ↗** o **Cerrar**.

**Resultado:** el archivo `.ics` se guarda en `Descargas/Her`, el aviso se envía por correo o se abre el evento en Google Calendar.

**Nota:** la integración directa con la API de Google Calendar no está disponible en la interfaz del móvil; para usarla, exporta el `.ics` o abre el enlace de Google Calendar. Enviar avisos por correo requiere la configuración de correo.

<p align="center">
  <img src="imagenes/agenda.jpeg" alt="Pantalla de Agenda con un evento nuevo" width="420">
  <br>
  <em>Figura 18. Agenda: nuevo evento.</em>
</p>

### 5.16 Skills · **Beta**

**Para qué sirve:** instalar y gestionar «skills», instrucciones o guías extra que la IA puede usar en las respuestas.

**Cómo se accede:** menú lateral → **Skills**, o botón **Skills** del cuadro de texto.

1. Pega un enlace de GitHub, de un `.zip` o de un `.md` y pulsa **Instalar enlace**, o pulsa **Elegir ZIP…** para instalar desde un archivo local.
2. En la lista de skills, marca la casilla **siempre** si quieres que se aplique siempre, o elimina las que ya no necesites.
3. Desde el botón **Skills** del chat, elige las skills y pulsa **Para todo el chat** o **Para esta pregunta**.

**Resultado:** las skills activas aparecen como etiquetas (*⚡ nombre · chat* o *· pregunta*) y se tienen en cuenta al responder.

**Nota:** las skills se aplican en el chat; revisa el contenido antes de instalar skills de terceros.

<p align="center">
  <img src="imagenes/skills.jpeg" alt="Pantalla de Skills" width="420">
  <br>
  <em>Figura 19. Gestión de Skills.</em>
</p>

### 5.17 Carpeta de trabajo de la IA · **Beta**

**Para qué sirve:** indicar una carpeta de trabajo para la IA y abrirla desde la app.

**Cómo se accede:** menú lateral → **Carpeta**.

1. Escribe la ruta de la carpeta que quieras usar como carpeta de trabajo.
2. Pulsa **Guardar** para guardarla, o **Abrir carpeta** para abrirla. **Cancelar** cierra el diálogo sin cambios.

**Resultado:** la ruta queda guardada y se añade a la información que recibe la IA (excepto con OpenRouter).

**Importante:** esta versión de la APK **no da a la IA acceso al sistema de archivos del teléfono**. Aunque indiques una carpeta, la IA no puede leer ni escribir archivos por sí sola: debes adjuntarlos al mensaje.

<p align="center">
  <img src="imagenes/selecion%20de%20carpeta.jpeg" alt="Diálogo de carpeta de trabajo" width="420">
  <br>
  <em>Figura 20. Diálogo de carpeta de trabajo.</em>
</p>

---

## 6. Flujos de trabajo comunes

### 6.1 Preparar una conversación con una imagen

1. Configura una clave de OpenRouter en **Claves API** y selecciona OpenRouter como proveedor.
2. Pulsa el clip y adjunta una imagen (máximo 8 MB).
3. Escribe qué quieres saber o qué hacer con la imagen y pulsa **Enviar**.
4. Si la respuesta incluye código, pulsa **Abrir** para revisarlo o guardarlo desde el panel.

**Resultado:** obtienes una respuesta basada en la imagen y, si procede, un documento guardado desde el panel.

### 6.2 Trabajar con PDF

1. Abre Herramientas → **Unir PDF** y combina los archivos que necesites.
2. Usa **Extraer páginas** si quieres quedarte solo con algunas páginas de un PDF.
3. Si quieres que la IA resuma un PDF, adjúntalo directamente en el chat (debe tener texto legible, no ser un escaneo).
4. Recoge los resultados en `Descargas/Her` con el botón **Abrir carpeta**.

**Resultado:** tienes los PDF ya combinados o recortados en tu carpeta de descargas y, si lo pediste, un resumen en el chat.

### 6.3 Descargar audio de YouTube y traducir un texto

1. Abre Herramientas → **YouTube**, pega el enlace y pulsa **Comprobar enlace**.
2. Elige **Solo audio (música)** y pulsa **Descargar**. El archivo M4A queda en `Descargas/Her`.
3. Abre Herramientas → **Traducir**, pega un texto, elige el idioma y pulsa **Hacer**.
4. Pulsa **Copiar resultado** para llevarte la traducción.

**Resultado:** el audio está descargado y la traducción en el portapapeles.

### 6.4 Crear un evento y enviar el aviso por correo

1. Si aún no lo has hecho, configura tu cuenta en Herramientas → **Configuración de cuenta de correo**.
2. Abre **Agenda** desde el menú lateral y rellena título, inicio, fin y avisos.
3. Escribe el destinatario del aviso o deja vacío para usar el destino por defecto.
4. Pulsa **Enviar por correo** o **Guardar .ics**.
5. Para añadirlo a tu calendario de Google, pulsa **Abrir en Google Calendar ↗**.

**Resultado:** el aviso sale por correo y/o tienes el archivo `.ics` guardado para importarlo en tu calendario.

---

## 7. Atajos y configuración

En el móvil no hay atajos de teclado; la interacción es mediante botones y gestos. Estos son los controles principales:

| Control | Acción |
|---|---|
| `☰` (barra superior) | Alterna el menú lateral: barra de iconos → menú completo → oculto. |
| Atrás (Android) | Cierra el diálogo, herramienta, panel o menú que esté abierto, en ese orden. |
| Tocar fuera del menú | Cierra el menú lateral superpuesto. |
| Botón `⋯` del cuadro de texto | Muestra u oculta opciones del cuadro de texto (adjuntar, Skills, proveedor, modelo). |
| Contador de tokens | Abre el diálogo del límite de tokens: guardar límite (mínimo 1000) o poner a cero. |
| `Enviar` / `Detener` | Envía el mensaje o interrumpe la respuesta en curso. |
| `Regenerar` | Vuelve a generar la última respuesta de la IA. |

**Configuración:**

- **Tema:** Claro u Oscuro. Por defecto, Oscuro.
- **Límite de tokens:** 100 000 por defecto, ajustable desde el contador. Aviso al 80 % de consumo.
- **Claves API:** sección Claves API del menú lateral.
- **Correo:** Herramientas → Configuración de cuenta de correo (servidor `smtp.gmail.com`, puerto `465` por defecto).
- **Carpeta de trabajo:** menú lateral → Carpeta.
- **Datos e historial:** se guardan en el almacenamiento privado de la app; los archivos generados van a `Descargas/Her`.

---

## 8. Funciones en pruebas y limitaciones

| Función | Estado | Nota |
|---|---|---|
| Chat con IA (proveedores y adjuntos) | Estable | Requiere clave API e Internet. |
| Panel de código y vista previa | Estable | — |
| Redactar o mejorar / Traducir | Estable | Requiere al menos una clave API. |
| Unir PDF / Extraer páginas / Imágenes a PDF | Estable | PDF de hasta 25 MB, sin contraseña. |
| Proyectos e instrucciones de proyecto | Beta | Puede cambiar la forma de agrupar chats. |
| YouTube | Beta | Sin ffmpeg: audio M4A y vídeo hasta ~720p. Requiere cookies.txt si YouTube pide verificación. |
| Correo | Beta | Depende del servidor SMTP; Gmail requiere contraseña de aplicación. |
| Agenda | Beta | Integración directa con Google Calendar no disponible en móvil; exporta .ics o usa el enlace. |
| Skills | Beta | Revisa las skills de terceros antes de instalarlas. |
| Carpeta de trabajo | Beta | La IA no tiene acceso al sistema de archivos; adjunta los archivos al mensaje. |

**Limitaciones conocidas:**

- No hay OCR: los PDF escaneados y las imágenes de texto no se leen como texto en el chat.
- No hay conversión de PDF a Word ni a JPG.
- Las imágenes adjuntas solo funcionan con OpenRouter.
- Tamaño máximo por adjunto: 8 MB. Caracteres por archivo: 60 000 (16 000 con Groq). Adjuntos de correo: 24 MB en total.
- El historial enviado a la IA se limita a los últimos 40 mensajes.
- YouTube: un vídeo cada vez, sin listas, canales ni directos; los vídeos con DRM no se pueden descargar.
- Las claves API, chats y configuración se borran al desinstalar la app.

**Cómo reportar un error:** si encuentras un fallo, anota la versión (0.1), el proveedor y modelo usados, los pasos que seguiste, el mensaje de error y, si puedes, una captura. Adjunta esa información al reporte del proyecto. Antes de enviar capturas, tapa claves API, correos, contraseñas y cookies.

---

## 9. Solución de problemas (FAQ)

### La app se abre directamente en Claves API y no me deja chatear

**Causa:** no hay ninguna clave API guardada.
**Solución:** consigue una clave de un proveedor (por ejemplo, OpenRouter) y pégala en su campo. Pulsa Guardar y vuelve al chat.

### El chat responde con un aviso de que no hay clave o proveedor

**Causa:** el proveedor seleccionado no tiene clave o no hay conexión.
**Solución:** revisa «Claves API», elige un proveedor con clave en el selector y comprueba tu conexión a Internet.

### Una herramienta de IA (Redactar/Traducir) no hace nada

**Causa:** falta una clave API o el texto está vacío.
**Solución:** configura al menos un proveedor en «Claves API», escribe o pega el texto y pulsa **Hacer**.

### Al adjuntar una imagen la IA no la entiende

**Causa:** el proveedor seleccionado no admite imágenes. Solo OpenRouter las admite.
**Solución:** selecciona OpenRouter como proveedor y vuelve a enviar la imagen.

### Un PDF adjunto no se lee o aparece vacío

**Causa:** el PDF es un escaneo sin texto (no hay OCR) o supera los límites.
**Solución:** usa un PDF con texto seleccionable, de menos de 8 MB y 60 000 caracteres. Con Groq, reduce el texto a 16 000 caracteres o cambia de proveedor.

### «Unir PDF» o «Extraer páginas» falla

**Causa:** algún PDF está protegido con contraseña o supera 25 MB, o no se seleccionaron suficientes archivos (Unir necesita al menos dos).
**Solución:** quita la contraseña del PDF, usa archivos menores de 25 MB y selecciona al menos dos PDF.

### YouTube da error 403, pide verificación o dice «Falta el entorno JavaScript»

**Causa:** YouTube solicita cookies o el vídeo está protegido con DRM; «Falta el entorno JavaScript» indica que la APK no incluye ese componente.
**Solución:** prueba con otro vídeo o con «Solo audio». Si pide verificación, abre Cookies y elige un `cookies.txt` exportado desde un navegador del PC. Si aparece el aviso de JavaScript, usa otra APK o vídeo.

### Gmail rechaza el envío de correo

**Causa:** la contraseña normal de la cuenta no sirve para SMTP.
**Solución:** activa la verificación en dos pasos en tu cuenta de Google, genera una contraseña de aplicación de 16 caracteres y pégala en «Contraseña de aplicación». Comprueba servidor `smtp.gmail.com`, puerto `465` y que tu correo esté bien escrito.

### No encuentro los archivos generados

**Causa:** los archivos se guardan en la carpeta de descargas del teléfono, no dentro de la app.
**Solución:** abre la app de Archivos o Descargas y busca `Descargas/Her`. También puedes usar el botón **Abrir carpeta** del mensaje de confirmación.

### La IA no puede leer los archivos de mi carpeta

**Causa:** la carpeta de trabajo es solo una referencia en el prompt; esta versión no da a la IA acceso al sistema de archivos.
**Solución:** adjunta los archivos al mensaje con el botón de clip.

### Se ha agotado el límite de tokens

**Causa:** las conversaciones de la sesión han consumido el límite configurado.
**Solución:** pulsa el contador de tokens, amplía el límite (mínimo 1000) o pulsa **Poner a cero** para reiniciar el consumo de la sesión.

### Un vídeo de YouTube no descarga en alta calidad

**Causa:** esta APK no incluye ffmpeg y solo admite vídeo con audio hasta ~720p.
**Solución:** elige 720p o inferior, o descarga «Solo audio» en M4A.

---

## 10. Glosario e historial

**API:** interfaz que permite a Her comunicarse con un servicio externo, como un proveedor de IA o un servidor de correo.

**Clave API:** código secreto que te identifica ante un proveedor de IA. No lo compartas ni lo muestres en capturas.

**Proveedor:** servicio que sirve el modelo de IA: OpenRouter, Groq, Gemini, Claude o DeepSeek.

**Modelo:** el modelo concreto de IA que responde en el chat, dentro de un proveedor.

**Token:** unidad aproximada de texto que usan los modelos de IA. El contador de Her muestra el consumo de la sesión y el límite configurado.

**Skills:** instrucciones o guías extra que se pueden instalar y aplicar a la IA en un chat o en una pregunta concreta.

**Proyecto:** agrupación de chats con instrucciones comunes para la IA.

**SMTP:** protocolo que se usa para enviar correo. Her se configura con el servidor SMTP de tu cuenta.

**Contraseña de aplicación:** contraseña especial de 16 caracteres que usan servicios como Gmail para permitir el envío por SMTP sin usar la contraseña normal.

**cookies.txt:** archivo con las cookies de una sesión de navegador del PC que puede ayudar a YouTube cuando pide verificación.

**ffmpeg:** herramienta para procesar audio y vídeo. No está incluida en esta APK, por lo que el vídeo con audio se limita a ~720p y el audio se guarda en M4A.

**DRM:** protección de contenido de algunos vídeos que impide su descarga.

**Beta:** función en pruebas que puede fallar o cambiar en próximas versiones.

### Historial de versiones

| Versión | Fecha | Cambios |
|---|---|---|
| 0.1 | 31 de diciembre de 2026 | Versión inicial del manual para la APK de pruebas de Her (`instalador_her.apk`). |

---

<sub>Her · Manual de usuario · 31 de diciembre de 2026<br>Documento generado para acompañar una versión en fase de pruebas.</sub>
