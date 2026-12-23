# ⚙️ Instagram AutoPost n8n

Automatización de n8n para generar y publicar contenido en Instagram de forma programada. La plantilla se puede adaptar a distintos rubros mediante la configuración de los prompts, las credenciales y los horarios.

El flujo genera un texto con un modelo de chat y una imagen con Cloudflare Workers AI; después sube la imagen a Cloudinary y la publica mediante la API oficial de Meta. La plantilla utiliza Google Gemini para el texto, pero se puede reemplazar por otro modelo de chat compatible con el AI Agent de n8n.

**Schedule Trigger → AI Agent → HTTP Request → Convert to File → Cloudinary → Create Instagram Media → Publish to Instagram**

![Flujo de publicación automática en n8n](images/workflow.png)

## Tecnologías utilizadas

| Tecnología | Función |
|---|---|
| **n8n** | Orquesta el flujo y programa las publicaciones. |
| **Google Gemini** | Genera el texto de las publicaciones. Puede sustituirse por otro modelo compatible con el AI Agent de n8n. |
| **Cloudflare Workers AI** | Genera imágenes con el modelo FLUX.1 Schnell. |
| **Cloudinary** | Aloja las imágenes y proporciona una URL accesible para Meta. |
| **API de Meta** | Crea el contenido y lo publica en la cuenta profesional. |
| **Dokploy** | Opción utilizada en la guía para desplegar n8n; el flujo puede adaptarse a otros entornos. |

## Requisitos

- Una instancia de n8n accesible, con almacenamiento persistente. La guía de despliegue usa **Dokploy en un VPS** como ejemplo; también puedes adaptar el flujo a Docker Compose u otro entorno compatible con n8n. Si ya tienes n8n, puedes omitir el despliegue.
- Una **cuenta profesional de Instagram**, de tipo Empresa o Creador, y acceso a Meta for Developers. Una cuenta personal no es compatible con la publicación mediante esta API.
- Credenciales y acceso a un **modelo de chat compatible con n8n**. La plantilla incluye Google Gemini como opción predeterminada.
- Una cuenta de **Cloudflare Workers AI**, su Account ID y un token con permiso para ejecutar el modelo de imagen.
- Una cuenta de **Cloudinary**, con Cloud Name, API Key y API Secret.
- La plantilla [instagram-autopost-n8n.json](instagram-autopost-n8n.json).

Las cuotas, los precios y la disponibilidad dependen de cada servicio y pueden cambiar. Verifica el modelo de chat elegido, la cuota de Workers AI y las condiciones de Cloudinary y Meta antes de activar el flujo. El modelo de chat elegido se utiliza para el texto; no es necesario que genere imágenes.

## 1. Configurar Meta e Instagram

Los siguientes pasos utilizan la configuración de **inicio de sesión unificado** de Meta. Las pantallas y los requisitos pueden cambiar.

1. Convierte la cuenta de Instagram en **profesional** y accede a ella.
2. Entra en [Meta for Developers](https://developers.facebook.com/) con tu cuenta de Facebook, completa el registro y crea una app de tipo **Negocios**. Agrega el producto **Instagram**.
3. En la configuración de la API de Instagram, conecta el portfolio comercial que administra la cuenta. Si no tienes uno, sigue las opciones de Meta para crearlo.
4. En **Roles de la app**, invita la cuenta profesional como **Evaluador de Instagram**. Acepta la invitación desde Instagram web en **Configuración → Apps y sitios web → Invitaciones de prueba** y comprueba que ya no figure como pendiente.
5. En **Configuración de la API con inicio de sesión unificado**, crea y selecciona una configuración. Revisa los permisos: para la prueba se utilizaron `instagram_basic` e `instagram_content_publish`; la plantilla de Meta puede incluir permisos adicionales. Conserva los apropiados para tu caso y revisa cuáles son obligatorios.
6. En **Generar tokens de acceso**, selecciona la cuenta, autoriza los permisos y guarda el token de forma segura. Si Meta indica que falta una configuración, comprueba que la creada en el paso anterior esté seleccionada.

El acceso a cuentas sin roles u otros usos puede requerir acceso avanzado, revisión de la app o verificación del negocio. Sigue los requisitos vigentes de Meta y consulta la [documentación de la API de Instagram](https://developers.facebook.com/docs/instagram-platform/).

## 2. Preparar n8n

Si ya cuentas con una instancia de n8n, puedes continuar con la importación del workflow. Si necesitas desplegar una, los siguientes pasos utilizan Dokploy como ejemplo:

1. Crea un proyecto y selecciona **Create Service → Template → n8n**. La plantilla simple con SQLite puede ser suficiente para comenzar; PostgreSQL es otra opción si tu instalación lo necesita.
2. Revisa la imagen oficial en **General → Compose File**. El flujo original se probó con `docker.n8n.io/n8nio/n8n:3.7.4`; consulta la versión estable y sus cambios antes de instalar o actualizar. Fijar una versión permite controlar las actualizaciones.
3. Comprueba que `/home/node/.n8n` esté montado en un volumen persistente, por ejemplo `n8n_data:/home/node/.n8n`. Ese volumen conserva la base de datos y otros datos necesarios para recuperar las credenciales. Respáldalo y evita eliminarlo al recrear el contenedor.
4. Configura el acceso a n8n. Se recomienda un subdominio con HTTPS y certificado válido. En **Domains**, selecciona el servicio Compose `n8n` y el puerto interno `5678`, o los valores correspondientes a tu instalación. La configuración de DNS y certificados depende del proveedor y del proxy utilizados.
5. En **Environment**, ajusta `N8N_HOST`, `N8N_PORT` y `GENERIC_TIMEZONE` a tu dominio, puerto y zona horaria. Para una instalación detrás de un proxy HTTPS, revisa también `N8N_PROTOCOL`, `N8N_WEBHOOK_URL`, `N8N_SECURE_COOKIE` y la configuración de proxy. n8n documenta `N8N_PROXY_HOPS=1` para su ejemplo de proxy inverso; comprueba que coincida con tu arquitectura y que el proxy transmita correctamente las cabeceras. Consulta la [guía de n8n para proxy inverso](https://docs.n8n.io/hosting/configuration/configuration-examples/webhook-url/).
6. Despliega el servicio, verifica HTTPS y crea la cuenta propietaria de n8n. Revisa los logs y conserva copias de seguridad del volumen.

### Variables de entorno del ejemplo

La plantilla de Dokploy probada utiliza variables en **Environment** y las pasa al contenedor desde `environment:` en el Compose. Adapta los valores a tu instalación:

| Variable | Uso |
|---|---|
| `N8N_HOST` | Dominio o nombre de host utilizado para acceder a n8n. |
| `N8N_PORT` | Puerto interno de n8n; en la plantilla se usa `5678`. |
| `GENERIC_TIMEZONE` | Zona horaria predeterminada, por ejemplo `America/Argentina/Buenos_Aires`. El workflow puede tener una zona propia. |
| `N8N_PROTOCOL` | Protocolo de acceso externo: `https` en el ejemplo con proxy y certificado. |
| `NODE_ENV` | La plantilla utiliza `production`. |
| `N8N_WEBHOOK_URL` | URL pública base para webhooks, por ejemplo `https://n8n.tudominio.com/`. |
| `N8N_SECURE_COOKIE` | `true` cuando se accede mediante HTTPS. |
| `N8N_ENFORCE_SETTINGS_FILE_PERMISSIONS` | `true` para que n8n ajuste los permisos de su archivo de configuración. |
| `N8N_PROXY_HOPS` | Número de saltos de proxy confiables. La documentación de n8n utiliza `1` en su ejemplo; verifica tu arquitectura antes de configurarlo. |
| `N8N_DISABLE_UI` | Opcional: `true` desactiva la interfaz web. Para volver a usar el panel, quita la variable o usa `false` y vuelve a desplegar. |

Si usas un Compose con lista bajo `environment:`, cada entrada se escribe como `- NOMBRE=valor`. Cuando un valor referencia `${N8N_HOST}`, define `N8N_HOST` en **Environment** de Dokploy. No dupliques variables con valores contradictorios. `N8N_DISABLE_UI=true` no bloquea necesariamente la API ni otras rutas y no sustituye un control de acceso. Los workflows publicados deben continuar ejecutándose mientras n8n esté disponible; verifica el comportamiento en tu instalación después de desplegar.

## 3. Importar el workflow

1. En n8n, crea un workflow nuevo.
2. Abre el menú de tres puntos junto al nombre y selecciona **Import JSON**.
3. Selecciona [instagram-autopost-n8n.json](instagram-autopost-n8n.json).
4. Revisa los nodos y mantén el flujo sin publicar mientras completas la configuración.

En una instancia que ya tiene credenciales, n8n puede seleccionar alguna compatible al importar. Comprueba la credencial de cada nodo

## 4. Configurar credenciales y marcadores

| Servicio | Nodo o credencial en n8n | Qué configurar |
|---|---|---|
| Modelo de chat | **Google Gemini Chat Model** en la plantilla | Configura una credencial y un modelo disponible para tu proyecto. Si usas otro proveedor, reemplaza este nodo por su modelo de chat compatible y conéctalo al puerto **Chat Model** del AI Agent. |
| Cloudflare Workers AI | **HTTP Request → Bearer Auth** | Guarda el token en una credencial Bearer y reemplaza `TU_ACCOUNT_ID` en la URL por tu Account ID. No incluyas el token en la URL. |
| Cloudinary | **Upload an asset from file data → Cloudinary account** | Guarda Cloud Name, API Key y API Secret del mismo entorno. La operación usa el archivo binario `data`. |
| Meta | **Create Instagram Media** y **Publish to Instagram** | Selecciona la credencial Facebook Graph API con el token de Meta y sustituye `ID_DE_INSTAGRAM` en **Node** de ambos nodos. |

En Cloudflare, el Account ID y la creación del token se encuentran en **Workers AI → REST API**. En Cloudinary, el Cloud Name aparece en el panel y las claves se gestionan en **Settings → API Keys**. Sus interfaces y permisos pueden variar.

Al cambiar de proveedor, revisa sus credenciales, disponibilidad, cuotas y costos; prueba que el AI Agent siga devolviendo el texto en `output` antes de continuar. Mantén los secretos en las credenciales de n8n; no los pegues en prompts ni los incluyas en capturas o repositorios. Verifica la disponibilidad del modelo y las cuotas de tu proyecto antes de ejecutar el flujo.

### Obtener el ID de Instagram

Para obtener el identificador de la cuenta con el token de inicio de sesión unificado, puedes hacer una consulta de lectura desde un nodo **Facebook Graph API**:

- **Credential:** token de Meta guardado en n8n.
- **Method:** `GET`.
- **Graph API Version:** una versión compatible; en la prueba se usó `v25.0`.
- **Node:** `me`.
- **Edge:** `assigned_instagram_accounts`.

Ejecuta el nodo y toma el `id` de la cuenta que quieres utilizar. Esta consulta no publica contenido.

## 5. Personalizar el contenido y los horarios

| Qué cambiar | Dónde configurarlo | Qué revisar |
|---|---|---|
| Texto y rubro | **AI Agent → Parameters → Prompt (User Message)** | Nombre del negocio, servicio, público, beneficios verificables, tono, idioma, llamada a la acción y restricciones. Usa **Define below**; `Notes` no es el prompt. |
| Imagen | **HTTP Request → Send Body → JSON → `prompt`** | Tema, estilo, colores y elementos visuales. La plantilla pide una imagen sin letras, pero el modelo puede no respetarlo siempre. |
| Frecuencia | **Schedule Trigger → Trigger Rules** | La plantilla trae dos horarios de ejemplo, **10:00 y 19:00**. Ajusta, agrega o elimina reglas según necesites. |
| Zona horaria | **Workflow Settings** y configuración de la instancia | Elige la zona adecuada. La zona del workflow puede prevalecer sobre `GENERIC_TIMEZONE`; comprueba la salida del trigger. |
| Graph API | **Graph API Version** en ambos nodos de Meta | La prueba usó `v25.0`; verifica que esté disponible y sea compatible con tu app. |

Los prompts de texto e imagen se ejecutan por separado. Puedes darles el mismo contexto, pero el flujo no garantiza que coincidan en cada detalle ni evita contenido repetido. Si quieres variar temas de forma coordinada, tendrás que agregar una fuente común y adaptar ambos nodos.

## 6. Revisar conexiones y probar

La plantilla conserva las conexiones del flujo probado. Verifica especialmente estos valores:

1. **HTTP Request** llama a Workers AI y devuelve la imagen en `result.image` en formato base64.
2. **Convert to File** usa **Move Base64 String to File**, con `result.image` como entrada y `data` como campo binario de salida.
3. **Cloudinary** utiliza **Upload File**, campo `data` y tipo **Image**. La respuesta debe incluir una `secure_url` accesible por Meta.
4. **Create Instagram Media** usa `POST`, tu ID de Instagram y el edge `media`. El parámetro `image_url` usa `{{ $json.secure_url }}`; `caption` usa `{{ $('AI Agent').item.json.output }}` para leer el texto del agente.
5. **Publish to Instagram** usa `POST`, el mismo ID y el edge `media_publish`. El parámetro `creation_id` usa `{{ $json.id }}` para leer el ID del contenedor creado en el paso anterior.

Las expresiones suponen los nombres y conexiones de la plantilla. Si cambias la estructura, verifica las vistas previas y ajusta las referencias.

Prueba primero los nodos por separado y revisa el texto y la imagen. **El último nodo realiza una publicación real**; ejecútalo solo cuando quieras publicar. Si una respuesta es incierta o falla, revisa Instagram y la ejecución antes de reintentar para evitar duplicados. La plantilla no incluye aprobación previa ni una comprobación automática de duplicados.

## 7. Publicar y supervisar

Cuando la prueba sea correcta y hayas revisado horarios y zona horaria, pulsa **Publish** en n8n para habilitar el Schedule Trigger. Una ejecución manual no activa la programación. La instancia de n8n y el entorno donde se ejecuta deben estar disponibles en los horarios configurados.

Después de la primera ejecución programada, revisa **Executions** y confirma la publicación en Instagram. Supervisa errores y cuotas; puedes agregar un workflow de notificación si necesitas avisos de fallos.

## Mantenimiento

- Respalda los datos persistentes de n8n.
- Consulta periódicamente las cuotas, permisos y condiciones de los proveedores.
- Si vuelves a exportar el workflow, revisa IDs, URLs, prompts, datos fijados y referencias de credenciales antes de compartirlo. No publiques secretos introducidos directamente en nodos.
- La configuración de dominio, HTTPS y privacidad depende del entorno. Una cabecera `noindex` puede solicitar que los buscadores no indexen el panel, pero no restringe el acceso.


---

Desarrollado por Jsoza