<p align="center">
  <img src="imagenes/icono.png" width="112" alt="Icono de Hugo">
</p>

<h1 align="center">Hugo IA</h1>

<p align="center">
  Un asistente en español que vive en tu Mac.<br>
  Conversa, recuerda, organiza tus tareas y te ayuda a programar en Flutter.
</p>

<p align="center">
  <a href="https://github.com/ryxploit/Hugo-IA-descargas/releases/latest/download/Hugo-IA.dmg"><b>⬇ Descargar para Mac</b></a>
  &nbsp;|&nbsp;
  <a href="https://github.com/ryxploit/Hugo-IA-descargas/releases/latest">Novedades</a>
  &nbsp;|&nbsp;
  <a href="#preguntas-frecuentes">Preguntas frecuentes</a>
</p>

![Hugo contesta con algo que se le contó en otra conversación](imagenes/chat.png)

La inteligencia artificial corre dentro de tu computadora. No necesitas cuenta ni
suscripción, y tus conversaciones y archivos se quedan contigo.

## ¿Funciona en mi Mac?

| Necesitas | Cómo saberlo |
|---|---|
| Chip de Apple (M1 o posterior) | Menú de la manzana, arriba a la izquierda → **Acerca de esta Mac** |
| macOS 14 o posterior | Ahí mismo |
| Unos 4.5 GB libres | **Configuración del Sistema → General → Almacenamiento** |

Con 8 GB de RAM funciona; con 16 GB va más holgado. No hay versión para Windows, para
Mac con Intel ni para teléfonos.

## Instalar

1. [Descarga Hugo](https://github.com/ryxploit/Hugo-IA-descargas/releases/latest/download/Hugo-IA.dmg) y abre el archivo.
2. Arrastra **Hugo IA** a la carpeta **Aplicaciones**.
3. Abre Hugo desde Aplicaciones. La primera vez, macOS dirá que no puede verificarlo.
   Cierra el aviso, ve a **Configuración del Sistema → Privacidad y seguridad**, baja
   hasta el aviso de Hugo y elige **Abrir de todos modos**.
4. Escribe tu nombre y deja que descargue su modelo: 2.5 GB, una sola vez. Si se corta,
   sigue donde iba.

**¿Por qué sale ese aviso?** Apple lo muestra con las apps que no están inscritas en su
programa de desarrolladores, que es de pago. Descarga Hugo solo desde esta página.

**¿Tenías una versión anterior llamada `hugoia`?** Ciérrala y mándala a la Papelera. Tus
chats, tareas y modelos no se borran.

## Actualizar

Desde la versión 1.3.0, Hugo te avisa cuando hay una versión nueva y te enseña qué
cambió. Elige **Instalar actualización** y él se reemplaza y se vuelve a abrir.

También puedes buscarla cuando quieras en **Ajustes → Buscar actualizaciones**.

## Qué puedes hacer

### Para el día a día

- **Pregunta lo que sea.** Busca en la web y te enseña de dónde lo sacó. También te da el
  clima y convierte monedas.
- **Que recuerde.** "¿Qué te conté del alquiler?" encuentra lo que dijiste de la renta en
  otra conversación.
- **Dale tus archivos.** Lee PDF, textos, imágenes o una carpeta completa.
- **Organízate.** "Recuérdame pagar la luz el viernes" crea la tarea.
- **Escribe mejor.** Correos, cartas, resúmenes y planes.
- **Háblale o escúchalo.** Entiende el dictado y lee en voz alta.

### Para trabajar

- **Enséñale tu forma de hacer las cosas** con skills: instrucciones que carga cuando
  hacen falta. Trae cinco, como correo formal y resumen de junta.
- **Llámalo desde cualquier app** con Control + Opción + H.

![El tablero de tareas de Hugo](imagenes/tareas.png)

### Para programar en Flutter

- **Cambia tu código contigo al mando.** Dice qué entendió, enseña qué quita y qué pone,
  y no guarda nada hasta que aceptas.
- **Prueba tu app** en el simulador de iPhone, en el emulador de Android o en el
  navegador, y reporta los errores con su archivo y renglón.
- **Deja trabajo para después**, con la Mac despierta y Hugo abierto.
- **Conecta tus servidores MCP** que usen `https://` y no pidan cuenta.

![Hugo propone un cambio de código y espera tu aprobación](imagenes/codigo.png)

Para el simulador de iPhone instala Flutter y Xcode; para Android, Flutter y Android Studio.

## Qué tan bueno es

Hugo usa un modelo pequeño, de los que caben en una laptop. Estos resultados son de pruebas
propias, con el modelo real, en una MacBook Air M1 de 8 GB:

| Prueba | Resultado |
|---|---|
| Acciones, como tareas, correos y mapas | 19 de 19 |
| Cuentas y problemas | 8 de 8 |
| Encontrar lo que contaste en otro chat | 37 de 38 |
| Preguntas de datos con búsqueda web | 5 de 6 |
| Cambios cortos de código en Flutter | 19 de 24 |

Es bueno para lo cotidiano y para cambios de código chicos. En encargos largos se equivoca
más. **Comprueba siempre los datos importantes**, sobre todo de salud, dinero o trámites.

## Tu privacidad

Tus conversaciones, tareas y documentos se guardan solo en tu Mac. Esto es lo que sí usa
internet:

| Cuándo | Qué sale | A dónde |
|---|---|---|
| Buscas algo en la web | El texto de la búsqueda y los enlaces que pegues | Exa; si falla, Parallel o Wikipedia |
| Preguntas el clima | La ciudad | Open-Meteo |
| Conviertes monedas | Las monedas | Frankfurter |
| Preguntas por documentación de Flutter | El nombre del paquete y palabras de tu pregunta | Context7 |
| Usas un MCP que agregaste | Lo que Hugo te enseña antes de pedirte permiso | Ese servidor |
| Descargas los modelos | Nada tuyo | Hugging Face |
| Hugo busca una versión nueva | Nada tuyo | GitHub |

La búsqueda web y el aviso de versiones se apagan en **Ajustes**. Como cualquier sitio,
esos servicios ven tu dirección IP.

En páginas ajenas, Hugo no compra, no borra, no envía formularios y no escribe contraseñas
ni tarjetas. Eso lo haces tú.

## Preguntas frecuentes

<details>
<summary><b>¿Cuesta algo?</b></summary>

No. Tampoco pide cuenta. Los servicios de búsqueda son gratuitos y tienen un tope de
consultas.
</details>

<details>
<summary><b>¿Funciona sin internet?</b></summary>

Sí, después de descargar el modelo. Sin internet no busca en la web, ni da el clima, ni
convierte monedas.
</details>

<details>
<summary><b>¿Mi Mac se va a calentar?</b></summary>

Se entibia con respuestas largas seguidas. Hugo enseña la temperatura y la RAM en verde,
amarillo o rojo; en rojo se detiene y libera memoria.
</details>

<details>
<summary><b>¿Cómo paso mis chats a otra Mac?</b></summary>

En **Ajustes → Guardar una copia**, y en la otra Mac, **Recuperar una copia**. Ese archivo
no lleva contraseña: guárdalo en un lugar seguro.
</details>

<details>
<summary><b>¿Cómo activo la memoria de otras conversaciones?</b></summary>

En **Ajustes → Recordar conversaciones anteriores**, descarga su modelo (165 MB). Ahí
mismo se apaga. Si borras un chat, Hugo también lo olvida.
</details>

<details>
<summary><b>¿Por qué no me llegan los recordatorios de macOS?</b></summary>

macOS los bloquea porque la app no tiene firma de Apple. Los avisos salen dentro de Hugo.
Por lo mismo, después de actualizar puede volver a pedirte el permiso del micrófono.
</details>

<details>
<summary><b>¿Cómo sé que una actualización es auténtica?</b></summary>

Cada versión y la lista de versiones van firmadas. Hugo comprueba la firma antes de
instalar y rechaza cualquier archivo alterado.
</details>

<details>
<summary><b>¿Cómo lo desinstalo?</b></summary>

Cierra Hugo y manda **Hugo IA** a la Papelera. Para borrar también tus chats y los modelos,
borra la carpeta `~/Library/Containers/com.example.hugoia`. Eso no se puede deshacer.
</details>

## ¿Algo falla?

[Cuéntalo aquí](https://github.com/ryxploit/Hugo-IA-descargas/issues/new) con tu versión de
Hugo (**Ajustes → Versión**), tu modelo de Mac y qué estabas haciendo. Es una página
pública: no pongas conversaciones ni datos personales.

## Hecho con

[Gemma 4](https://huggingface.co/litert-community/gemma-4-E2B-it-litert-lm) y
EmbeddingGemma 2, de Google; [LiteRT-LM](https://github.com/google-ai-edge/LiteRT-LM),
[Flutter](https://flutter.dev) y [Sparkle](https://sparkle-project.org). El clima viene de
[Open-Meteo](https://open-meteo.com) (CC BY 4.0), solo para uso no comercial.

Hugo es un proyecto independiente, sin relación con Google ni con Apple. Aquí están las
descargas; el código no es público.
