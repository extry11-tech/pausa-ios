# Saveout para iPhone

App de iPhone de Saveout hecha con [Capacitor](https://capacitorjs.com). Abre `https://app.usepausa.app` dentro de la app, así que **cualquier cambio en la web app sale también en el iPhone sin publicar otra versión**. Este repositorio solo tiene la «carcasa» nativa: icono, pantalla de carga, pantalla sin conexión y el plugin de pagos de Apple (RevenueCat). No tiene claves ni código de la web.

Lo que cambia dentro de la app está en la web app (`extry11-tech/pausas-for-profits`, `src/lib/app-nativa.ts`):

- Pago con Apple (RevenueCat) en vez de Paddle, con los precios de la App Store y «Restaurar compras».
- «Continuar con Apple» nativo (Face ID, sin contraseña) en vez de «Continuar con Google» (Google no deja iniciar sesión dentro de apps), y sin aviso de «añadir a la pantalla de inicio».
- Las suscripciones de Apple llegan al servidor por `/api/public/payments/apple` y dan acceso igual que las de Paddle.

## Compilar

GitHub lo compila solo en un Mac en cada cambio (`.github/workflows/ios.yml`, trabajo «compilar»): comprueba que el proyecto está bien, sin firmar. El repositorio es público para que esos minutos de Mac no cuenten en la cuota de GitHub.

## Lo que falta para tenerla en el iPhone y en la App Store

### 1. Cuenta de Apple Developer (Diego)
Alta en <https://developer.apple.com/programs/enroll/> con tu Apple ID (99 $/año). Apple verifica la identidad; suele tardar 1-2 días.

### 2. App en App Store Connect (Diego, 5 min)
En <https://appstoreconnect.apple.com> → Apps → «+» → Nueva app:
- Plataforma iOS, nombre «Saveout», idioma principal Español (España).
- ID de paquete (Bundle ID): **`app.usepausa`** (si no sale en la lista, créalo en developer.apple.com → Identifiers, con la capacidad **Sign in with Apple** marcada).

**Iniciar sesión con Apple:** Supabase → Authentication → Sign In / Providers → Apple → activar y en «Client IDs» poner `app.usepausa`. Para la app de iPhone no hace falta clave secreta (la app manda el token de Apple y Supabase lo comprueba).
- SKU: `pausa-ios`.

### 3. Suscripciones (Diego)
App Store Connect → tu app → Monetización → Suscripciones → crea un grupo «Saveout» con dos suscripciones:
- ID de producto **`pausa_monthly`**: 1 mes.
- ID de producto **`pausa_annual`**: 1 año.

A cada una: precio, nombre visible y una oferta introductoria «Prueba gratis» de **1 semana** (Apple no deja 10 días; la web también da 7). Firma también el acuerdo de «Apps de pago» y los datos bancarios y fiscales (Acuerdos, impuestos y banca), y únete al Small Business Program para pagar un 15% en vez de un 30%.

### 4. RevenueCat (gratis hasta 2.500 $/mes de ingresos)
1. Cuenta en <https://app.revenuecat.com>, proyecto «Saveout», app de App Store con el bundle `app.usepausa` y la clave «In-App Purchase» de App Store Connect.
2. Productos `pausa_monthly` y `pausa_annual`; una offering «default» (actual) con los paquetes Mensual y Anual.
3. **Clave pública de iOS** (empieza por `appl_`): va en la web app como `VITE_REVENUECAT_IOS_KEY` (en `.env`; es pública, como la de Supabase).
4. Integrations → Webhooks: URL `https://app.usepausa.app/api/public/payments/apple` y un «Authorization header» inventado y largo. El mismo valor va como **secreto** `REVENUECAT_WEBHOOK_AUTH` en el Worker de Cloudflare (`pausa-app` → Settings → Variables and Secrets). No lo pegues en ningún chat.

### 5. Subir a TestFlight desde GitHub
1. App Store Connect → Usuarios y acceso → Integraciones → claves de API de App Store Connect → genera una con rol **Admin**. Descarga el `.p8` (solo se puede una vez).
2. En este repositorio → Settings → Secrets and variables → Actions:
   - Variable `APPLE_TEAM_ID`: el Team ID (developer.apple.com → Membership).
   - Secretos `ASC_KEY_ID`, `ASC_ISSUER_ID` y `ASC_KEY_P8` (el contenido del `.p8`).
3. Actions → «iOS» → Run workflow → marca «Firmar y subir a TestFlight». A los ~15 min aparece en TestFlight y la instalas en tu iPhone con la app TestFlight.

### 6. Revisión de Apple
- Ficha de la App Store: todo el texto (nombre, subtítulo, descripción, palabras clave, privacidad, notas para el revisor) está en [`app-store/ficha.md`](app-store/ficha.md), listo para copiar. Faltan las capturas de iPhone 6,9".
- Cuenta de prueba para el revisor (correo y contraseña) con el onboarding hecho.
- En «Privacidad de la app»: correo (cuenta), compras y datos de uso (PostHog).
