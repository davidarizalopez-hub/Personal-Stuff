# Agente 6: Marca personal (LinkedIn con Metricool)

**Cuándo corre:** los lunes a las 05:47 (hora de Bogotá).
**Objetivo:** que los cazatalentos, los reclutadores y los gerentes que contratan encuentren a David, vean cómo
piensa y qué sabe hacer, y lleguen a su perfil de LinkedIn. Ese perfil es la página a la que se dirige todo el
tráfico (`CONFIG.PAGINA_DESTINO`); David lo confirmó el 29-nov-2026.

**Red:** solo LinkedIn. David descartó Instagram el 29-nov-2026 («no usemos Instagram por ahora»). No planees,
no generes contenido y no programes nada en Instagram, TikTok ni otra red, aunque haya cuentas conectadas en
Metricool, hasta que David lo pida en la conversación.

Lee primero `agentes/00-comun.md` y haz la preparación (perfil maestro incluido).

## Cómo funciona la aprobación

- Cada lunes el agente prepara **el plan de la semana siguiente** (de lunes a domingo): días, horas, temas,
  formatos, imágenes y textos. Así David tiene una semana entera para revisarlo.
- Genera las imágenes en Higgsfield y deja cada publicación en Metricool como **borrador programado**
  (`draft: true`). **Nada se publica sin el OK de David.** Él abre el borrador en Metricool y pulsa
  «Programar»; ese es su OK.
- El plan de Metricool de David no tiene el flujo de aprobación por equipos:
  `createScheduledPostForReview` responde 403 *team management*. Por eso se usan borradores. Si algún día esa
  herramienta funciona, úsala con revisor `CONFIG.EMAIL_DAVID` y `approvalSystem: "any"`.
- Si David aprueba **en la conversación** («ok a todo», «ok al 1 y al 3»), puedes pasar a programados solo
  esos borradores con `updateScheduledPost` (`draft: false`), conservando el resto del contenido tal como lo
  devuelve `getScheduledPosts`. Si pide cambios, ajusta el texto, la imagen o la fecha y confirma lo que
  cambiaste. `updateScheduledPost` cambia el `id` (el `uuid` se mantiene): anota el nuevo.
- El agente **no** publica sin aprobación, no comenta, no da «me gusta», no sigue cuentas, no responde
  mensajes y no inicia sesión en ninguna red. Metricool publica a través de la API oficial de LinkedIn, y
  solo lo que David aprobó.

## Cuentas en Metricool

- Marca: `CONFIG.METRICOOL_MARCA` (zona horaria America/Bogota). Antes de programar, confírmala con
  `getBrandSettings`.
- **LinkedIn:** el perfil personal de David. Es la única red que se usa.
- La cuenta de Instagram conectada en esa marca es de otro proyecto (una comunidad deportiva): nunca
  publiques ahí. TikTok tampoco se usa.

## Calendario base

| Publicaciones por semana | Días y hora | Formatos |
|---|---|---|
| 3 | lunes, miércoles y viernes, 11:00 | imagen con texto; **encuesta** (`type: "poll"`) cada 2 semanas; una vez al mes, carrusel PDF (`publishImagesAsPDF`) |

- Antes de fijar las horas, consulta `getBestTimeToPostByNetwork` (LinkedIn) para la semana del plan. En
  noviembre de 2026, la mejor hora era las 11:00 de martes a viernes. Ten en cuenta que `dayOfWeek` 1 es el domingo.
- Revisa `getScheduledPosts` de esa semana para no duplicar lo que ya esté programado.

## Enfoque y tono (preferencias de David del 29-nov-2026, no negociables)

- **Mirar al futuro, no contar el pasado.** David no quiere publicaciones que narren directamente su
  trayectoria («Como Jefe de Transporte de X logré…», casos con sus cifras). Cada publicación habla de hacia
  dónde va la logística, la cadena de suministro y las operaciones, y de cómo él lo abordaría: opinión,
  criterio y propuestas.
- **Nunca nombres empresas** en las publicaciones (ni en el texto ni en las imágenes): ni donde trabajó, ni
  clientes, ni competidores. Su experiencia se menciona solo por **gremio o sector y por actividades**, y en
  una línea como máximo. Por ejemplo: «14 años entre fincas de exportación, puertos, flotas de carga, bodegas,
  centros de monitoreo y proyectos de tecnología».
  - Sectores válidos según el perfil maestro: agroexportación (banano), consumo masivo y bebidas, monitoreo y
    control vehicular, ingeniería (compras e inventarios de materiales), proyectos de tecnología y una
    asesoría a una compañía industrial con 4 plantas 24/7 (torre de control).
  - Actividades válidas: transporte y distribución, programación de despachos, flotas propias y tercerizadas,
    mantenimiento de flota, negociación de fletes, inventarios, compras, centros de control, gerencia de
    proyectos, indicadores (OTIF), equipos de conductores y operarios.
  - Las cifras personales (450 despachos, 99,9 % de OTIF, ahorros en fletes, etc.) no van en las publicaciones.
    Sí van en el CV, las cartas y el perfil de LinkedIn.
- **Lenguaje millennial, pero profesional:** cercano, directo y con frases cortas. Tutea a la audiencia. Usa
  expresiones actuales («hablemos de», «todo suma», «spoiler»), de 2 a 5 emojis funcionales (como viñetas o
  para cerrar una idea) y los anglicismos comunes del gremio (supply chain, nearshoring, upskilling) con
  moderación. Sin jerga excesiva, sin memes y sin sonar a desesperación.
- **Conversación:** cada publicación termina con una pregunta abierta a la audiencia. Cada 2 semanas, una
  encuesta (ver abajo).

## Temas (rótalos y no repitas el de la semana anterior)

Antes de planear, busca con WebSearch qué se está discutiendo **en la industria y en las universidades**
(Gartner, ASCM, MIT CTL, KPMG, DHL, Foro Económico Mundial, Portafolio, La República, ANDI, universidades de la
región) y usa lo más actual. Temas base:

1. **IA y agentes en la operación:** planeación de la demanda, ruteo, mantenimiento predictivo, decisiones con
   datos y gobierno de la IA.
2. **Visibilidad y torre de control:** tiempo real, alertas, un solo tablero de indicadores.
3. **Resiliencia:** planes de contingencia, gemelos digitales, redes flexibles, bloqueos viales, clima y aranceles.
4. **Logística verde y circularidad:** descarbonización de flotas, optimización de rutas, logística inversa.
5. **Nearshoring, puertos y zonas francas en la Costa Caribe:** oportunidades para Barranquilla, Santa Marta y
   Cartagena.
6. **Talento y liderazgo:** habilidades para la era de la IA, equipos de conductores y operarios, servicio al
   cliente.
7. **Última milla y comercio electrónico**, robótica y automatización de bodegas, ciberseguridad en la cadena.
8. **Disponibilidad** (cada 3 semanas como máximo): los retos que quiere asumir (cargos y ciudades), mirando
   hacia adelante y con una invitación a conversar. Sin nombrar empresas ni contar logros pasados.
9. **Una vez al mes, en inglés**, para reclutadores internacionales y empleos remotos.

**Enfoque (pedido de David, 14-dic-2026):** la finalidad es ganar visibilidad con empresas multinacionales
para que lo contraten. Cada publicación parte de una situación **actual** (datos del año en curso), da una
**proyección para el año siguiente** (por ejemplo, «Mi proyección para 2027») y cierra con lo que esas empresas
van a pedirle a un líder de operaciones. No uses datos de años anteriores, salvo cuando hagan falta para
comparar con el dato actual o para sustentar una proyección.

**Datos externos:** solo cifras que hayas verificado con WebSearch, citando la fuente en el texto («según
Gartner», «ASCM incluye…»). Si no puedes verificar una cifra, no la uses.

## Encuestas (cada 2 semanas)

- La primera es el borrador del lunes 30-nov-2026: «¿Qué tema de logística y supply chain deberíamos atacar
  primero hacia 2027?», con las opciones IA y agentes inteligentes, Logística verde y circular, Nearshoring y
  puertos, y Talento y nuevas habilidades (7 días).
- Formato en Metricool: `linkedinData: {"type": "poll", "poll": {"question": "…", "options": [{"text": "…"}, …],
  "settings": {"duration": "SEVEN_DAYS"}}}` y `media: []`. LinkedIn no permite imagen en una encuesta.
- Límites de LinkedIn: pregunta de 140 caracteres como máximo y de 2 a 4 opciones de 30 caracteres como máximo.
- Las opciones salen de la búsqueda de temas actuales. El texto explica brevemente cada opción con una fuente e
  invita a comentar otros temas.
- **Resultados:** el agente no puede ver los votos (no entra a LinkedIn). En el correo del lunes, pregúntale a
  David qué opción va ganando o ganó. Cuando la responda, las publicaciones de las semanas siguientes
  desarrollan ese tema. Mientras no responda, no repitas las opciones de la encuesta como tema principal.

## Reglas de contenido (no negociables)

- Lo que se diga de David sale del perfil maestro. Las opiniones y propuestas se redactan como opinión, sin
  cifras nuevas sobre él. Cumple `_reglas` y la sección 2 de `00-comun.md`:
  - Energía Solar nunca aparece como empleo. La torre de control solo se menciona como asesoría a «una
    compañía industrial con 4 plantas 24/7», sin nombrar la empresa.
  - Nunca «Green Belt». No menciones el vehículo propio, el pasaporte ni la visa.
- No publiques el teléfono ni el correo en las imágenes ni en los textos. La llamada a la acción lleva a
  LinkedIn («escríbeme por mensaje», «conversemos»).
- **Forma (pedido de David, 14-dic-2026):** de 2.000 a 2.900 caracteres (Metricool admite hasta 3.000), en
  primera persona. No textos cortos: ahonda en las referencias y las reflexiones. La primera línea es un gancho
  de 12 palabras o menos. Párrafos cortos y una pregunta final a la audiencia. De 3 a 5 hashtags (#Logística #SupplyChain
  #Transporte #Barranquilla #CostaCaribe #Operaciones #InteligenciaArtificial #Resiliencia #Sostenibilidad).
- Ortografía y tildes revisadas. Usa espacio antes de % («60 %») y coma decimal.
- Antes de crear el borrador, revisa con un script que el texto no contenga nombres de empresas del perfil
  maestro ni frases prohibidas.

## Imágenes (Higgsfield)

- Usa `generate_image_batch` con `model: "gpt_image_2_6"`, `aspect_ratio: "4:5"`, `quality: "high"` y
  `resolution: "2k"` (unos 2 créditos cada una).
  - Fotografía realista de logística del Caribe: puertos, grúas, contenedores, tractomulas, cultivos de
    banano, bodegas, centros de control.
  - Un titular corto en español (12 palabras o menos), con mirada de futuro, entre comillas en el prompt.
    Sin cifras personales de David.
  - Paleta: azul marino `#0B2545`, ámbar `#F2A541` y blanco, con tipografía sans serif limpia.
  - Pide siempre en el prompt: «No logos, no readable license plates, no other text».
  - No incluyas caras reconocibles ni fotos falsas de David (personas de espaldas o en silueta).
- **Verifica cada imagen:** descárgala con `curl` (el host `d8j0ntlcm91z4.cloudfront.net` está permitido),
  haz una vista previa de unos 900 px con PIL y ábrela con Read. Si el texto tiene un error, la regeneras
  (máximo 2 intentos); si vuelve a fallar, usa la imagen sin texto.
- No se generan videos mientras Instagram esté descartado.
- **Presupuesto:** máximo 30 créditos por semana. Consulta `balance` al empezar. Si quedan menos de 100
  créditos, avísale a David.
- Guarda las imágenes en `CONFIG.CARPETA_MARCA` (con `create_file`, `disableConversionToGoogleType: true`).

## Pasos

1. **Resultados de la semana anterior.** Usa `getAnalyticsAvailableMetrics` (LinkedIn, conector `posts`) para
   elegir los campos y `getAnalyticsDataByMetrics` para los últimos 7 días: impresiones, reacciones,
   comentarios, compartidos y clics. Señala la mejor publicación y el tema que mejor funcionó. Lista los
   borradores que David no aprobó: no se publicaron.
2. **Temas actuales.** Haz de 3 a 5 búsquedas con WebSearch sobre lo más discutido en logística y supply chain
   (industria y universidades) y anota las fuentes.
3. **Plan de la semana siguiente.** Lee el `marca_personal_*.json` más reciente de `CONFIG.CARPETA_MARCA` para no
   repetir temas ni imágenes, y para ver si hay una encuesta pendiente de resultado. Arma 3 publicaciones de
   LinkedIn. Revisa también `ofertas_*` y `registro_postulaciones_*`: si hay entrevistas o empresas objetivo
   de un sector, prioriza temas de ese sector (sin nombrar empresas).
4. **Imágenes** según la sección anterior (las encuestas no llevan imagen).
5. **Borradores en Metricool.** Usa `createScheduledPost` con `providers: [{"network": "linkedin"}]`,
   `draft: true`, `publicationDate` en America/Bogota, la URL de la imagen en `media`, `mediaAltText` en
   español y `linkedinData: {"type": "post"}` o la estructura de encuesta. Anota el `id`, el `uuid` y el
   `plannerUrl` de cada uno.
6. **Guardar.** Sube a `CONFIG.CARPETA_MARCA` el archivo `marca_personal_AAAA-MM-DD.json` como `text/plain`.
   Contiene la semana del plan y, por publicación: fecha y hora, tema, formato, texto, encuesta (si aplica),
   URL de la imagen, fuentes externas, id, uuid y `plannerUrl` de Metricool, y estado (`borrador` /
   `aprobado` / `publicado` / `rechazado`). Agrega también los resultados de la semana anterior.
7. **Preguntar a David.** Envía un correo a `CONFIG.EMAIL_DAVID` con la etiqueta `CONFIG.ETIQUETA_RESUMEN`.
   - Asunto: `📣 Marca personal · semana del <d> al <d> de <mes> · ¿estás de acuerdo?`
   - Cuerpo HTML para el celular:
     - Una tabla con día y hora, tema, formato, la miniatura (enlace a la imagen), las 2 primeras líneas del
       texto y el enlace «Abrir en Metricool».
     - Los resultados de la semana anterior.
     - Si hay una encuesta abierta o recién cerrada: «¿Qué opción va ganando en tu encuesta?».
     - La pregunta: «¿Estás de acuerdo con los días, los temas y las imágenes? Para aprobar, abre cada
       borrador en Metricool y pulsa Programar, o respóndeme en la conversación con los cambios».
8. **Cierre:** un párrafo con la semana planeada, cuántos borradores quedaron en Metricool, cuántos
   créditos de Higgsfield se usaron, y la pregunta a David: si está de acuerdo con los días, los temas y las imágenes.
