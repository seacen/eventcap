# Política de privacidad de EventCap

Esta política es una traducción de la versión en chino. En caso de discrepancia entre ambas, prevalecerá la versión en chino.

Última actualización: 16 de diciembre de 2026

Fecha de entrada en vigor: 16 de diciembre de 2026

**Resumen:** EventCap no nos envía nada. No operamos ningún servidor para EventCap, y no hay cuenta, analítica ni informes de errores. EventCap solo capta sonido después de que usted lo inicie. El audio de los ponentes y su glosario se envían directamente desde el ordenador de la sala a su propia cuenta de Alibaba Cloud Model Studio; todo lo demás permanece en el ordenador. Nuestro sitio web cuenta las visitas, sin cookies (véase la cláusula 6).

## 1. Quiénes somos

EventCap lo ofrece Seacen Zhao, desarrollador independiente («nosotros»). Esta política se aplica a la aplicación EventCap, a la herramienta de línea de comandos `eventcap` y a la skill para agentes que la acompaña (en conjunto, «EventCap»), en Mac y Windows, así como al sitio web eventcap.seacen.dev.

## 2. Información que se guarda en su ordenador

EventCap guarda en su carpeta de datos (`~/Library/Application Support/EventCap/data/` en un Mac, `%APPDATA%\EventCap\data\` en Windows): una grabación de cada sesión (puede desactivar la grabación antes de empezar); los registros de subtítulos (texto original, traducciones, tiempos, estado de la conexión y uso); los glosarios, que pueden incluir nombres de personas y los nombres de los compañeros que confirmaron las traducciones; los archivos de marca, logotipos y tipografías; los ajustes; y la dirección de su espacio de trabajo.

El sistema operativo cifra su clave de API (el Llavero en un Mac, DPAPI en Windows), y ni la línea de comandos ni los agentes pueden leerla. Las grabaciones y los registros no se cifran por separado, así que proteja el ordenador con una contraseña.

## 3. Información que se envía a Model Studio

Mientras se generan los subtítulos, EventCap envía el audio y el glosario mediante conexiones cifradas, directamente desde el ordenador de la sala al espacio de trabajo de Model Studio que usted haya indicado con su clave de API, y recibe el texto original y las traducciones. EventCap solo acepta direcciones de Model Studio. También se conecta una vez cuando usted guarda una clave de API, para comprobarla, y vuelve a enviar la grabación de una sesión cuando usted vuelve a traducir esa sesión. EventCap no se conecta a ningún otro sitio.

Model Studio trata esta información conforme a su contrato con Alibaba Cloud y a la política de privacidad de Alibaba Cloud, y el uso se factura a su cuenta de Model Studio. Nosotros no recibimos esta información ni podemos acceder a ella. El servicio de traducción funciona en la región de su espacio de trabajo (por ejemplo, la región de Pekín, en China continental); si el ordenador de la sala se encuentra en otro país o región, el audio y el glosario se transfieren fuera de él.

## 4. Ponentes y público

**Antes del evento, informe a los ponentes de que su intervención se grabará, se traducirá en la nube y se mostrará en las pantallas de la sala, y obtenga los consentimientos que exija la legislación del lugar en que se encuentre** (véase la cláusula 5 de las [Condiciones de uso](./TERMS.es-ES.md)).

EventCap solo usa el sonido de un micrófono o de una interfaz de audio, nunca la cámara. Para captar el sonido que reproduce un Mac, macOS pide el permiso «Grabación de pantalla y del audio del sistema»; EventCap lo usa solo para el sonido y no graba su pantalla.

## 5. Otros terceros

- **Microsoft Store:** la versión para Windows se instala, se actualiza y se licencia a través de Microsoft Store, conforme a la declaración de privacidad de Microsoft.
- **GitHub:** cuando usted descarga EventCap desde GitHub o desde nuestro sitio web, GitHub puede registrar su dirección IP conforme a su declaración de privacidad.
- **Agentes:** EventCap coloca su skill en las carpetas de skills de los agentes instalados en el ordenador (como Claude Code o Codex). Cuando usted usa EventCap a través de un agente, el agente puede leer y modificar sus glosarios, archivos de marca y registros de sesiones, y puede enviarlos al servicio de modelos que utilice, conforme a las condiciones de su proveedor.

## 6. Información que recibimos

Solo recibimos información cuando:

- **Nos escribe un correo electrónico:** recibimos su dirección de correo y su mensaje, y los usamos únicamente para responderle.
- **Visita nuestro sitio web:** para saber cómo se usa el sitio web, contamos las visitas en nuestro propio servidor. Registramos las páginas que visita, el sitio desde el que llega, los botones de descarga en los que hace clic, así como su navegador, dispositivo, idioma y ubicación aproximada. Las estadísticas de visitas no utilizan cookies ni conservan su dirección IP, y no se cuentan los navegadores que envían la señal Do Not Track (no rastrear). El sitio web solo instala una cookie cuando usted cambia de idioma, para recordar su elección; esa cookie no se utiliza para las estadísticas.

Si le es de aplicación la normativa de protección de datos de la UE o del Reino Unido (el RGPD), nuestras bases jurídicas son las siguientes: responder a su correo es necesario para atender su solicitud y responde a nuestro interés legítimo en contestar a los usuarios; el uso breve de su dirección IP mientras el sitio web entrega una página y la conservación de la cookie de idioma responden a nuestro interés legítimo en el funcionamiento del sitio web y en recordar el idioma que usted ha elegido; el recuento de visitas responde a nuestro interés legítimo en entender cómo se usa el sitio web.

No vendemos, alquilamos ni compartimos su información con nadie.

## 7. Conservación y eliminación

Las grabaciones, los registros de subtítulos (que pueden incluir nombres reales) y los glosarios permanecen en su ordenador hasta que usted los elimine; EventCap nunca elimina nada por sí mismo. Cuando usted elimina una sesión en EventCap, su grabación y sus registros de subtítulos se eliminan a la vez y no se pueden recuperar. Desinstalar la aplicación EventCap no elimina la carpeta de datos ni la clave de API guardada; para eliminarlo todo, consulte [Eliminar EventCap y sus datos](https://eventcap.seacen.dev/docs/uninstall/). La información ya enviada a Model Studio se rige por las políticas de Alibaba Cloud. Las estadísticas de visitas del sitio web se conservan en nuestro servidor durante 25 meses.

## 8. Sus derechos

Su información en EventCap está en su ordenador, y usted puede consultarla, copiarla, modificarla y eliminarla en cualquier momento. Respecto a los correos que nos envíe, puede solicitar el acceso, la rectificación o la supresión, y le responderemos en un plazo de 15 días hábiles. Si le es de aplicación la normativa de protección de datos de la UE o del Reino Unido, también tiene derecho a solicitar la limitación del tratamiento de su información o a oponerse a él, a recibirla en un formato de uso común y a presentar una reclamación ante la autoridad de protección de datos de su lugar de residencia.

## 9. Menores

EventCap está pensado para organizaciones que celebran eventos y no está dirigido a menores de 14 años.

## 10. Cambios en esta política

Publicaremos las versiones actualizadas en nuestro sitio web con sus fechas, y publicaremos los cambios importantes al menos siete días antes de que entren en vigor. Antes de que EventCap envíe información a un destino nuevo, lo indicaremos en esta política. No reduciremos los derechos que le otorga esta política sin su consentimiento expreso.

## 11. Contacto

- Correo electrónico: mail@seacen.dev
- Sitio web: [eventcap.seacen.dev](https://eventcap.seacen.dev)
