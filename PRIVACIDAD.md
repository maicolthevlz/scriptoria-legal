# Política de Privacidad — Scriptoria

Versión 1.1 · revisión editorial del 7 de diciembre de 2026

Responsable: Michael Velasquez. País: Colombia. Privacidad y soporte: vorancorporation@gmail.com.

Esta política describe qué datos trata Scriptoria, por qué, quién más los ve y qué puedes hacer al respecto.
Está escrita desde el inventario técnico real de la aplicación, no desde una plantilla. Si algo de lo que lees aquí no coincide con lo que hace la aplicación, es un error nuestro y queremos saberlo.

## Lo esencial, primero

Tu obra es privada por defecto. La sincronización envía contenido a los servidores de Scriptoria y sus proveedores de alojamiento. Story Compiler analiza localmente; La Musa es opcional y envía tu indicación, fragmentos y contexto recuperado del proyecto a proveedores de IA cuando autorizas una propuesta. No es necesario usar IA para escribir, guardar o exportar.

Recogemos métricas técnicas muestreadas de rendimiento: tipo de operación, área de la aplicación, plataforma, duración y contadores. No incluyen texto del manuscrito, títulos, direcciones ni parámetros de navegación. Los SDK de publicidad, notificaciones y compras también pueden tratar actividad y diagnósticos según sus políticas.

Cuando las compras de Google Play están habilitadas, la tienda procesa los datos de pago y recibimos un identificador de compra y su estado. La disponibilidad de compras depende de la versión y la tienda; esta política no afirma que exista facturación de Amazon.

## Qué datos tratamos

Cuenta e identidad: correo, credenciales gestionadas por Supabase Auth, nombre visible, avatar, preferencias y constancia de las versiones legales aceptadas. No guardamos la contraseña en texto claro en el perfil.

Tu obra: documentos, capítulos y escenas; versiones anteriores guardadas automáticamente; fichas de personajes, lugares y objetos; relaciones, cronologías y tramas; ideas y notas; Project DNA; e imágenes que subas. Las imágenes se guardan en un espacio privado y no son accesibles públicamente por URL.

Suscripción, cuando esté habilitada: el identificador de compra que entrega Google Play, el estado de tu suscripción y los permisos que concede. Usamos un identificador de cuenta ofuscado para ligar la compra a tu perfil sin revelar a Google quién eres dentro de Scriptoria.

Avisos: identificadores de dispositivo y cuenta, zona horaria y preferencias para entregar notificaciones y respetar los horarios. OneSignal también puede obtener zona horaria y señales técnicas desde su SDK.

El SDK de notificaciones recoge además, por su cuenta, señales técnicas de tu dispositivo: sistema operativo, modelo, idioma, zona horaria, país, operador de red, versión de la aplicación y datos de sesión. Scriptoria no solicita ubicación GPS para esta función; el tratamiento concreto depende de la configuración y versión del SDK.

Correo: tu dirección y un registro de qué plantilla se envió y con qué resultado. Ese registro no guarda ni el asunto ni el cuerpo del mensaje.

Publicidad: AdMob puede tratar identificadores publicitarios, dirección IP, ubicación aproximada inferida, interacciones y diagnósticos. UMP comprueba si se pueden solicitar anuncios y permite gestionar preferencias cuando corresponde. Cuando la modalidad Supporter está disponible, su derecho activo elimina los anuncios. La publicidad no condiciona el acceso a tu obra.

Persistencia local: borradores, cola de cambios y preferencias se guardan en el dispositivo; los cambios pendientes se envían al sincronizar. Desinstalar o borrar datos puede eliminar cambios aún no sincronizados. Conserva exportaciones y respaldos propios.

Dictado opcional: al pulsar el micrófono se solicita permiso de audio. El servicio de reconocimiento del dispositivo puede procesar voz en servidores de su proveedor; no garantizamos reconocimiento exclusivamente local. Puedes escribir sin activar el micrófono.

La Musa, únicamente cuando está habilitada y autorizas el envío: los destinatarios posibles son Gemini, Groq y Cloudflare AI, según tu selección y los proveedores habilitados. El contexto puede incluir capítulos, escenas, entidades, relaciones y canon. Sus condiciones y retenciones difieren; el servicio gratuito de Gemini puede utilizar entradas y salidas para mejorar productos. No envíes información sensible. Una denuncia de respuesta envía su identificador, motivo y comentario voluntario, sin adjuntar automáticamente tu obra.

## Con quién compartimos datos

| Proveedor | Para qué | ¿Recibe tu obra? |
| --- | --- | --- |
| Supabase | Alojar tu cuenta, tu obra y tus archivos | Sí — es donde vive tu cuenta |
| Cloudflare R2 | Almacenar imágenes y archivos adjuntos | Los archivos que subas, que pueden contener texto |
| Gemini, Groq y Cloudflare AI | Generar propuestas opcionales de La Musa | Sí: el contexto necesario para la propuesta autorizada |
| Google Play | Cobrar y validar la suscripción | No |
| Adapty | Gestionar el ciclo de vida de la suscripción | No |
| Resend | Entregar el correo transaccional | No |
| OneSignal | Entregar las notificaciones | No |
| Google AdMob | Mostrar anuncios en el plan gratuito | No |

No se debe interpretar el uso de Scriptoria como una garantía de que todos los proveedores de IA tienen las mismas condiciones sobre entrenamiento o retención. Puedes rechazar el envío a IA y continuar usando tu obra. La publicidad tiene su propio tratamiento de datos y controles de consentimiento.

Los proveedores pueden procesar información fuera de tu país, incluidos Estados Unidos y otras regiones de sus infraestructuras. Las regiones, contratos y garantías aplicables dependen de cada proveedor; no afirmamos que todos los datos permanezcan en Colombia o en la Unión Europea.

## Cuánto conservamos cada cosa

| Dato | Conservación |
| --- | --- |
| Cuenta y perfil | Mientras la cuenta exista |
| Tu obra y sus versiones | Mientras el proyecto exista en tu cuenta |
| Registros técnicos y de proveedores | Tienen ciclos de conservación propios; borrar la cuenta no demuestra su eliminación instantánea |
| Archivos remotos eliminados | Se ponen en una cola de limpieza; su eliminación física puede ser posterior a la confirmación de cuenta |
| Datos de suscripción | Mientras la cuenta exista, salvo obligación legal |
| Borradores sin conexión | Hasta sincronizar o borrar los datos de la app |

Enviar un proyecto a la papelera no equivale a borrarlo permanentemente. La eliminación de cuenta retira identidad y datos asociados de la base activa; la limpieza de archivos es diferida. Copias de infraestructura, registros sujetos a obligaciones legales y proveedores requieren sus propios plazos y procedimientos.

## Seguridad

Tu contenido está protegido por reglas de acceso a nivel de fila: la base de datos restringe el acceso según la titularidad y los permisos de colaboración autorizados, y esa comprobación ocurre en el servidor, no en la aplicación. Las credenciales privilegiadas de los proveedores deben permanecer en el servidor; la aplicación utiliza identificadores y claves públicas cuando son necesarios.

Ningún sistema es infalible. Si se produjera una brecha que afecte a tus derechos, te informaremos y lo notificaremos a la autoridad correspondiente en los plazos legalmente exigidos.

## Tus derechos

- Acceso — saber qué datos tenemos sobre ti.
- Rectificación — tu perfil y tus preferencias son editables desde Ajustes.
- Portabilidad — puedes exportar proyectos y datos de cuenta. La exportación de cuenta incluye referencias de archivos remotos, no todos sus binarios; revisa las limitaciones y descarga también tus adjuntos.
- Supresión — eliminar tu cuenta y su contenido desde Ajustes.
- Oposición y limitación — oponerte a tratamientos concretos, como los avisos opcionales o la publicidad personalizada.
- Retirar el consentimiento cuando el tratamiento se base en él, sin que afecte a lo hecho antes.

También puedes presentar una reclamación ante la autoridad de protección de datos de tu país. En Colombia, la Superintendencia de Industria y Comercio (SIC) es la autoridad competente. Para solicitar la eliminación fuera de la aplicación, consulta el centro legal o escribe al correo de privacidad.

## Menores

Scriptoria está dirigida a personas de 16 años o más. Si tienes 16 o 17 años, pueden ser necesarios el permiso y la intervención de tu representante legal según la legislación aplicable. Las herramientas de IA y la publicidad están sujetas además a requisitos específicos de sus proveedores.

## Cambios en esta política

Si cambiamos algo relevante publicaremos una versión nueva con su fecha y te lo comunicaremos dentro de la aplicación antes de que surta efecto. Guardamos constancia de qué versión aceptaste y cuándo, para poder decirte exactamente a qué diste tu conformidad.
