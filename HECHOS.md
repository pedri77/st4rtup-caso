# Hechos que afirma la página y su fuente

Rutas relativas al repositorio público del producto ([github.com/pedri77/st4rtup](https://github.com/pedri77/st4rtup)), revisado en solo lectura el 13-12-2026. El historial público empieza el 23-03-2026 (commit `2a06a28`) y el último commit es del 09-09-2026 (`b765009`). Solo se citan ficheros versionados. Lo que no se pudo verificar en el código no aparece en la página.

## Portada

| Afirmación | Fuente |
|---|---|
| CRM de ventas y marketing para startups | `frontend/src/pages/LandingPage.jsx:131` («CRM de ventas y marketing para startups»); `frontend/index.html:23`; `frontend/public/llms.txt:3`; mensaje del commit `2a06a28` («generic sales/marketing platform for startups») |
| Leads, pipeline, seguimiento, email, marketing y automatizaciones en una sola aplicación | `frontend/src/pages/LandingPage.jsx:101` («Pipeline, marketing, emails, llamadas IA, SEO y automatizaciones. Todo en un solo lugar»); rutas en `frontend/src/App.jsx:210-273` |
| Pensada para equipos pequeños que venden sin departamento comercial | `README.md:42` («run a full … sales cycle without a sales team»); `docs/ADR-001-architecture.md:11` |
| 23 automatizaciones predefinidas en el código | `backend/app/api/v1/endpoints/automations.py:442-464` (23 entradas con `code`) |
| La documentación habla de 22 | `backend/app/api/v1/endpoints/automations.py:436`; `README.md:16`, `:50`; `docs/ROADMAP.md:15` |
| 6 etapas de pipeline | `backend/app/models/enums.py:86-92` |
| 3 roles: administrador, comercial y lectura | `backend/app/models/enums.py:7-11` |
| 3 idiomas en la navegación (español, inglés, portugués) | `frontend/src/i18n/translations.js:2`, `:183`, `:364`; `docs/ROADMAP.md:88` («navegacion + acciones comunes») |
| Captura de la web del producto | `frontend/src/pages/LandingPage.jsx:101` (textos del hero), ruta `/` en `frontend/src/App.jsx:172` |
| En pausa desde noviembre de 2026, sin servicio, sin altas ni cobros, dominio con aviso de pausa | Estado del proyecto a diciembre de 2026 (decisión del propietario). No se da motivo. |

## Qué hacía

| Afirmación | Fuente |
|---|---|
| Nació como CRM interno de un fundador técnico que vendía solo | `docs/ADR-001-architecture.md:11`; `README.md:42` |
| En marzo de 2026 pasó a producto genérico para startups | commit `2a06a28` del 23-03-2026 («generic sales/marketing platform for startups»; «All sector-specific content … → generic startup») |
| Datos de cada cliente separados por organización | `backend/app/models/organization.py:1`, `:8-25`; `backend/app/core/tenant.py:1`; `backend/app/models/lead.py:14` (`org_id`); commit `0931265` del 26-03-2026 |
| Estados del lead: de nuevo a ganado, perdido o dormido | `backend/app/models/enums.py:16-24` |
| Origen del lead | `backend/app/models/enums.py:27-35` |
| Puntuación del lead | `backend/app/api/v1/endpoints/automations.py:449` (LD-04); `frontend/src/pages/LeadsPage.jsx:238` (`lead.score`) |
| Importación desde CSV | `frontend/src/components/LeadsImport.jsx:7` (PapaParse) |
| Contactos con rol, influencia y relación | `backend/app/models/enums.py:108-140` |
| Pipeline de 6 etapas en tabla o Kanban de arrastrar y soltar | `backend/app/models/enums.py:86-92`; `frontend/src/pages/PipelineKanbanPage.jsx:26-27`, `:118`; rutas `frontend/src/App.jsx:217-218` |
| Reglas de pipeline | `frontend/src/App.jsx:219` |
| Ofertas con ciclo borrador, enviada, aceptada, rechazada | `backend/app/models/enums.py:97-103`; `frontend/src/App.jsx:220` |
| Visitas presenciales, virtuales o telefónicas con resultado | `backend/app/models/enums.py:40-51`; `backend/app/models/crm.py:16` |
| Acciones con prioridad y fecha límite | `backend/app/models/enums.py:69-81` |
| Vista «Mi día» con pendiente y vencido | `frontend/src/App.jsx:210`; `frontend/src/pages/MyDayPage.jsx:103`, `:114` |
| Calendario unificado | `frontend/src/App.jsx:232`; `docs/ROADMAP.md:13` |
| Email con seis proveedores intercambiables | `backend/app/services/email_service.py:2` (Resend, Zoho ZeptoMail, Brevo, Amazon SES, Mailgun, SMTP) |
| Seguimiento de aperturas, clics y respuestas | `backend/app/models/enums.py:56-64`; `backend/app/api/v1/endpoints/email_tracking.py:27` (píxel) |
| Las interacciones con el email suman puntos | `backend/app/api/v1/endpoints/automations.py:443` (EM-02: +5 apertura, +10 clic, +20 respuesta) |
| Área de marketing: campañas, embudos, calendario editorial, UTM, analítica, centro de SEO | `frontend/src/App.jsx:259-265`, `:273` |
| Generación de contenido SEO asistida por IA | `docs/ROADMAP.md:28-29` |
| Encuestas NPS y CSAT con enlace público | `backend/app/models/survey.py:27`; `backend/app/api/v1/endpoints/surveys.py:379` (`/public/{token}`); `automations.py:461-462` |
| Revisiones mensuales y planes de cuenta | `backend/app/models/crm.py:91`, `:136`; `frontend/src/App.jsx:229` |
| Informes exportables a CSV y PDF | `frontend/src/App.jsx:255`; `docs/ROADMAP.md:14` |

## El recorrido de un lead

| Paso | Fuente |
|---|---|
| Entra por formulario web o importación por lotes | `automations.py:446` (LD-01), `:463` (IN-01) |
| Se puntúa por perfil e interacción | `automations.py:449` (LD-04), `:443` (EM-02) |
| Secuencia de bienvenida de 3 emails, días 0, 3 y 7 | `automations.py:442` (EM-01) |
| Tras la visita se crean acciones; las vencidas escalan | `automations.py:450` (VI-01), `:454` (AC-02) |
| Cambio de etapa dispara tareas; alerta a los 14 días sin actividad | `automations.py:456` (PI-01), `:458` (PI-03) |
| Encuesta NPS 30 días después de ganar; nota baja, acción urgente | `automations.py:461` (SV-01: «Si NPS < 7 → acción urgente») |

Todas las rutas de esta tabla son `backend/app/api/v1/endpoints/automations.py`.

## Automatizaciones

| Afirmación | Fuente |
|---|---|
| 23 automatizaciones en 8 áreas, nombres y códigos de la tabla | `backend/app/api/v1/endpoints/automations.py:442-464`; áreas en `backend/app/models/enums.py:162-170` |
| Disparador por webhook, horario (cron) o evento | campo `trigger_type` en `automations.py:442-464` |
| Se activaban desde la aplicación | `docs/ADR-001-architecture.md:61`; interruptor en `frontend/src/pages/AutomationsPage.jsx:602` |
| Motor interno para los flujos críticos; n8n opcional | `backend/app/core/workflow_engine.py:1-3` |
| Siempre a través de la API | `docs/ADR-001-architecture.md:55-59` |

## Arquitectura

| Afirmación | Fuente |
|---|---|
| React 18, Vite, Tailwind, React Query, Zustand | `frontend/package.json:22`, `:33`, `:41`, `:62`, `:63`; `docs/ADR-001-architecture.md:73-77` |
| FastAPI asíncrono, SQLAlchemy 2, Pydantic v2 | `backend/requirements.txt:2`, `:5`, `:10`; `ARCHITECTURE.md:83-86` |
| Monolito modular: endpoints → servicios → modelos | `docs/ADR-001-architecture.md:28-41`; `ARCHITECTURE.md:27-36` |
| PostgreSQL con enums nativos, UUID y JSONB | `docs/ADR-001-architecture.md:43-48`; `ARCHITECTURE.md:123-129` |
| Supabase Auth con JWT validado en cada petición | `docs/ADR-001-architecture.md:24`; `backend/app/core/security.py:41`, `:138` |
| Cada petición se resuelve a su organización | `backend/app/core/tenant.py:1` |
| Planificador APScheduler | `backend/app/core/scheduler.py:2`, `:6`; `backend/requirements.txt:40` |
| Motor de flujos por eventos del CRM | `backend/app/core/workflow_engine.py:5-17` |
| Webhooks salientes firmados con HMAC-SHA256 | `backend/app/services/webhook_dispatcher.py:35-36`; `README.md:239` (despacho HMAC hacia n8n) |
| Mensajería: Telegram, Slack y Teams | `backend/app/services/telegram_service.py`; `backend/app/services/slack_teams_service.py` |
| Modelos de IA de varios proveedores | `ARCHITECTURE.md:77` (`ai_chat_service.py`) |
| El alojamiento cambió durante el proyecto | `ARCHITECTURE.md:243` (nota de que el ADR cita un alojamiento distinto del usado después) |

## Capturas

Capturas reales del frontend del producto, tomadas el 13-12-2026 en local:

- Copia del directorio `frontend/` en una carpeta temporal, sin ningún fichero `.env*`, con dependencias instaladas con `npm ci --ignore-scripts`.
- Servidor de desarrollo de Vite arrancado con un entorno vacío (`env -i`) y solo tres variables ficticias: URL de Supabase apuntando a un puerto local cerrado, clave anónima de relleno y `VITE_API_URL=/api/v1`. No se arrancó el backend, ni planificadores, ni workers.
- Navegador automatizado (Playwright) que interceptaba todas las peticiones: las de `/api/` se respondían con datos ficticios escritos para la captura (empresas inventadas y `demo@example.com`); cualquier otra petición fuera de la propia página se abortaba. Ninguna petición salió del equipo y ninguna llegó a los servidores de Supabase.
- Sesión simulada con un token sin firma que el frontend solo decodifica en el navegador (`frontend/src/contexts/AuthContext.jsx`, rama de suplantación), sin pasar por Supabase.
- Antes de capturar se vaciaron del DOM los textos con importes o símbolos de moneda y se ocultaron los botones flotantes de la esquina inferior derecha. Las tipografías que el producto cargaba desde Google Fonts quedaron bloqueadas, así que las capturas usan la fuente de reserva del sistema.
- Los nombres de automatizaciones de la captura proceden del catálogo del código (`automations.py:442-464`); su estado de activación es ficticio.

## Decisiones

| Afirmación | Fuente |
|---|---|
| ADR-001, febrero de 2026 | `docs/ADR-001-architecture.md:1-4` |
| Monolito modular; microservicios no compensaban para pocos usuarios | `docs/ADR-001-architecture.md:28-41` |
| Enums, UUID y JSONB; seguridad de tipos y menos tablas auxiliares | `docs/ADR-001-architecture.md:43-51` |
| Automatizaciones vía API, sin acceso directo a la base de datos; validaciones y auditoría | `docs/ADR-001-architecture.md:53-63` |
| React Query y Zustand, Redux descartado | `docs/ADR-001-architecture.md:73-79` |
| El ADR descartaba multiempresa | `docs/ADR-001-architecture.md:49-51` |
| El producto final separa por organización, con plan, límites y miembros | `backend/app/models/organization.py:8-25`, `:28`; commit `0931265` (26-03-2026) |
| El ADR delegaba los flujos en n8n y el envío en un solo proveedor | `docs/ADR-001-architecture.md:53-71` |
| Después: motor interno (n8n opcional) y seis proveedores | `backend/app/core/workflow_engine.py:1-3`; `backend/app/services/email_service.py:2` |

## Dejado fuera a propósito

- Precios y planes (`frontend/src/pages/LandingPage.jsx:119-124`, `frontend/public/llms.txt:19-22`, `frontend/index.html:25-29`): el producto no cobra y la página no muestra importes.
- Testimonios y valoración media de la web (`frontend/src/pages/LandingPage.jsx:125-129`, `frontend/index.html:30`): no verificables.
- Recuentos de la documentación que no coinciden entre sí ni se pueden verificar con facilidad: «490+ endpoints», «470+ API endpoints», «48+ pages», «25+ integraciones», «7 AI providers».
- Llamadas con IA, WhatsApp, sala de negociación, agentes de IA y otros módulos anunciados en la web: existen en el código (por ejemplo `backend/app/services/retell_service.py:1`), pero no se revisó su grado de acabado; la página solo nombra la IA donde el código lo respalda.
- El posicionamiento como «plataforma de servicios centralizados para startups» (`frontend/index.html:39`, añadido en el commit `1079cb1` del 16-07-2026): lo construido es un CRM; la página lo describe como tal.
- Proveedores de alojamiento, servidores, clientes, métricas de uso y el motivo de la pausa.
