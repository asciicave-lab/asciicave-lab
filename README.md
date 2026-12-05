# Hola, soy Chris 👋

Desarrollador **full-stack autodidacta** y estudiante de **Física** en la UNED. Llevo más de 6 años dirigiendo mi propio centro de estudios y, en paralelo, construyo y publico mis propios productos: una banca online en Java, una app con IA para mi academia, una plataforma web, dos apps en Google Play y bots para directos.

- 🤖 Automatizo procesos con **n8n + IA**: mi **[asistente de la academia](https://github.com/asciicave-lab/asistente-academia)** clasifica con Gemini los mensajes de las familias y propone respuestas.
- 🏦 He construido **[BancaLab](https://github.com/asciicave-lab/banca-online)**, una banca online con **Java 21 + Spring Boot**, API Gateway y Web Components.
- 🌐 Creador de **[asciicave.com](https://asciicave.com)**, una plataforma de novelas web en español (web, PWA y app Android).
- 📱 Dos apps publicadas en **Google Play**.
- ⚙️ Me interesa sobre todo el **backend**, las **APIs** y la **automatización**.
- 🧪 De la Física me traigo el gusto por medir, depurar y entender por qué falla algo.

## 🛠️ Tecnologías

| Área | Herramientas |
|---|---|
| **Backend** | **Java 21 · Spring Boot · Spring Security · Spring Cloud Gateway · JPA/Hibernate** · Python · FastAPI · Node.js |
| **Frontend** | JavaScript · TypeScript · Lit (Web Components) · HTML · CSS · PWA |
| **Móvil** | Java · Android · Material 3 · Room |
| **Datos** | SQL · PostgreSQL · Flyway · Supabase · SQLite · SQLAlchemy · Alembic |
| **Automatización** | **n8n** · Webhooks · APIs REST · OpenAPI · OAuth2 / JWT · WebSockets |
| **IA** | **Gemini API** (salida estructurada JSON) · **Claude Code** |
| **Calidad y DevOps** | JUnit · Mockito · Testcontainers · pytest · **Docker** · **GitHub Actions** |
| **Herramientas** | Git · GitHub · Netlify · Android Studio |

## 🚀 Proyectos destacados

### [Asistente de la academia · App Android + n8n + IA](https://github.com/asciicave-lab/asistente-academia)
App **Android** (Java, Material 3) para las familias de mi centro de estudios, con **n8n como backend**: los mensajes llegan por **webhook**, **Gemini** los clasifica (falta, información, clase de prueba…) con **salida estructurada** y propone una respuesta, y el profesor la revisa en la app antes de enviarla por WhatsApp o email. Si la IA falla, un **plan B por reglas** mantiene el servicio funcionando. Claves por cabecera, validación de datos y tests del contrato app ↔ n8n.

### [BancaLab · Banca online con microservicios](https://github.com/asciicave-lab/banca-online) ![CI](https://github.com/asciicave-lab/banca-online/actions/workflows/ci.yml/badge.svg)
Núcleo transaccional en **Java 21 + Spring Boot 4**: cuentas, movimientos y transferencias atómicas con bloqueo pesimista (sin carreras ni interbloqueos), idempotencia y límite diario. **API Gateway** con Spring Cloud Gateway (JWT, roles, limitación de peticiones, `X-Request-Id`) y frontend con **Web Components en Lit**. 82 tests (JUnit, Mockito, **Testcontainers** con PostgreSQL real), Flyway, OpenAPI, **Docker Compose** e integración continua con **GitHub Actions**.

### [AsciiCave](https://github.com/asciicave-lab/asciicave) · [asciicave.com](https://asciicave.com)
Plataforma social para leer y escribir novelas web en español, hecha en solitario. Backend en **Supabase** (PostgreSQL con Row Level Security, triggers, Realtime), SPA en **JavaScript puro** con enrutado propio, funciones serverless en Netlify, SEO técnico y PWA. También está en [Google Play](https://play.google.com/store/apps/details?id=com.asciicave.twa).

### [Tienda online + automatizaciones n8n](https://github.com/asciicave-lab/proyectos-fastapi-n8n)
API REST con **FastAPI**: usuarios con roles y **JWT**, carrito y pedidos con máquina de estados, descuento de stock atómico, migraciones con **Alembic** y 29 tests con **pytest**. Conectada a **n8n** por webhooks para registrar ventas, generar un informe diario e importar productos desde CSV.

### [LabMate](https://github.com/asciicave-lab/labmate) · [Google Play](https://play.google.com/store/apps/details?id=com.labmate.app)
App **Android** (Java, Room) de cuaderno de laboratorio: propagación de incertidumbres, ajustes por mínimos cuadrados, gráficas con barras de error e informes en PDF. Funciona sin conexión.

### [Bots para streaming](https://github.com/asciicave-lab/bots-streaming)
Bots en **Node.js** que conectan directos de **TikTok** y **Twitch** (EventSub, OAuth2) con **Minecraft** por RCON, con **GTA V** a través de un mod en C# por WebSocket, y con un overlay de donaciones para OBS.

## 📫 Contacto

Las vías de contacto están en mi web, **[asciicave.com](https://asciicave.com)**. Estoy abierto a ofertas de **automatización con IA (n8n)** y de desarrollo **full-stack / backend**, en remoto o en la provincia de Cádiz.

---

<sub>🇬🇧 Self-taught full-stack developer and Physics student. AI-powered automation with n8n and Gemini, Java (Spring Boot), Python (FastAPI), JavaScript/TypeScript and Android. Open to AI automation, full-stack and backend roles (remote or Cádiz, Spain).</sub>
