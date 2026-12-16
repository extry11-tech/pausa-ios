# Ficha de Saveout en la App Store

Para copiar en App Store Connect. Idioma principal: **English (U.S.)**; segundo idioma: **Spanish (Mexico)** (Apple usa esa también para EE. UU. en español; si quieres España, añade Spanish (Spain) con el mismo texto).
Mensaje: ahorrar en delivery pidiendo menos, **sin dejar de pedir**. Precios en EE. UU.: 9,99 $/mes y 29,99 $/año, 1 semana gratis.

---

## English (U.S.)

**Name** (30): `Saveout: Save on Takeout`

**Subtitle** (30): `Order less. Save hundreds.`

**Keywords** (100, sin espacios tras las comas):
`doordash,ubereats,grubhub,delivery,food,spending,money,budget,saver,tracker,habit,challenge,eat out`

**Promotional text** (170, se puede cambiar sin revisión):
> You don't have to quit takeout. Set how many orders you want this month, log each one in a tap and watch the money you keep add up.

**Description** (4000):
> Takeout adds up fast. Saveout helps you spend less on food delivery without giving it up: you still order, just less often.
>
> HOW IT WORKS
> • Tell Saveout how often you order and what you usually spend.
> • See what delivery really costs you per month and per year.
> • Pick your monthly limit: for example, 4 orders instead of 12.
> • Log each order in one tap. Saveout keeps count and shows how many you have left.
>
> WATCH YOUR SAVINGS GROW
> • Your estimated savings this month and over a full year.
> • Month-by-month progress so you can see the habit change.
> • A heads-up when you have one order left, and a recap when your 30-day challenge ends.
>
> NO GUILT, NO DIET
> Saveout isn't about cutting out takeout or counting calories. It's about deciding how much you want to spend and keeping the rest.
>
> SUBSCRIPTION
> Saveout is free to try for 1 week. After the trial, Saveout costs $9.99/month or $29.99/year. Payment is charged to your Apple Account when the trial ends. Your subscription renews automatically unless you cancel at least 24 hours before the end of the current period. You can manage or cancel it in Settings → your name → Subscriptions.
>
> Terms: https://app.usepausa.app/terminos
> Privacy: https://app.usepausa.app/privacidad

**What's New** (primera versión): `First release. Set your monthly takeout limit and start saving.`

---

## Español (México)

**Nombre**: `Saveout: Ahorra en delivery`

**Subtítulo**: `Pide menos. Ahorra más.`

**Palabras clave**:
`rappi,ubereats,didi food,glovo,comida a domicilio,gasto,ahorro,dinero,presupuesto,hábito,reto`

**Texto promocional**:
> No tienes que dejar el delivery. Elige cuántos pedidos quieres hacer este mes, apúntalos con un toque y mira cuánto dinero te quedas.

**Descripción**:
> El delivery se come el sueldo sin que te des cuenta. Saveout te ayuda a gastar menos en comida a domicilio sin renunciar a ella: sigues pidiendo, solo que menos.
>
> CÓMO FUNCIONA
> • Cuéntale a Saveout cuántas veces pides y cuánto sueles gastar.
> • Mira lo que te cuesta el delivery al mes y al año.
> • Elige tu límite del mes: por ejemplo, 4 pedidos en vez de 12.
> • Apunta cada pedido con un toque. Saveout lleva la cuenta y te dice cuántos te quedan.
>
> MIRA CÓMO CRECE TU AHORRO
> • Tu ahorro estimado del mes y en un año.
> • Tu progreso mes a mes para ver cómo cambia el hábito.
> • Un aviso cuando te queda un pedido y un resumen al terminar tu reto de 30 días.
>
> SIN CULPA, SIN DIETAS
> Saveout no va de prohibirte nada ni de contar calorías. Va de decidir cuánto quieres gastar y quedarte con el resto.
>
> SUSCRIPCIÓN
> Saveout se puede probar gratis 1 semana. Después cuesta lo que indique la App Store en tu país, al mes o al año. El pago se carga en tu cuenta de Apple al terminar la prueba y se renueva automáticamente salvo que lo canceles al menos 24 horas antes del final del periodo, en Ajustes → tu nombre → Suscripciones.
>
> Términos: https://app.usepausa.app/terminos
> Privacidad: https://app.usepausa.app/privacidad

---

## Datos generales

| Campo | Valor |
|---|---|
| Categoría principal | Finance |
| Categoría secundaria | Lifestyle |
| Edad | 4+ |
| URL de soporte | https://usepausa.app (correo: hola@usepausa.app) |
| URL de marketing | https://usepausa.app |
| URL de privacidad | https://app.usepausa.app/privacidad |
| Licencia (EULA) | La estándar de Apple + enlace a https://app.usepausa.app/terminos en la descripción (ya está) |
| Copyright | `2026 Diego Alonso Vega` (o el nombre que salga en tu cuenta de Apple Developer) |
| Precio de la app | Gratis (con suscripciones) |
| Icono | Bolsa de delivery con botón de pausa: [`icono-1024.png`](icono-1024.png) (ya está en la app), original editable en [`icono.svg`](icono.svg) |

## Suscripciones (grupo «Saveout»)

| ID de producto | Nombre visible | Duración | Precio EE. UU. | Oferta |
|---|---|---|---|---|
| `pausa_annual` | Saveout Yearly | 1 año | 29,99 $ | Prueba gratis 1 semana |
| `pausa_monthly` | Saveout Monthly | 1 mes | 9,99 $ | Prueba gratis 1 semana |

Ordenar la anual primero (nivel 1). Para el resto de países, dejar que Apple calcule el equivalente.

## Privacidad de la app (App Store Connect → App Privacy)

¿Se usa para rastrear (tracking)? **No** en todo. No hace falta el aviso de rastreo (ATT).

| Dato | Vinculado al usuario | Para qué |
|---|---|---|
| Contact Info → Email Address | Sí | App Functionality |
| Identifiers → User ID | Sí | App Functionality, Analytics |
| Purchases → Purchase History | Sí | App Functionality |
| Financial Info → Other Financial Info (gasto por pedido, pedidos al mes) | Sí | App Functionality |
| Usage Data → Product Interaction (pantallas y funciones usadas, PostHog) | Sí | Analytics |

No se recogen: ubicación, contactos, fotos, salud, historial de navegación ni diagnósticos.

## Notas para el revisor (App Review Information)

**Cuenta de prueba:** se crea antes de mandar a revisión con acceso manual (como la de Diego), sin pagar. Usuario y contraseña van en el formulario, no aquí.

**Notes** (en inglés):
> Saveout helps people spend less on food delivery by setting a monthly order limit and tracking savings.
>
> An account is required because the user's challenge, order history and progress are stored on our server and synced between the iPhone app and the web app (app.usepausa.app), and because the subscription is linked to the account. Users can sign in with Apple or with email, and can delete their account in Profile → Delete my account.
>
> The demo account above already has an active subscription so you can review all features. New users can start the 1-week free trial with the in-app purchase products pausa_annual and pausa_monthly. "Restore purchases" is on the subscription screen.

## Capturas

Listas en [`capturas/`](capturas/), 1290 × 2796 (iPhone 6,7"/6,9"; App Store Connect las acepta para el tamaño de 6,9"). En este orden:
1. «See what takeout really costs you» — lo que cuesta el delivery al año.
2. «Pick your monthly limit» — elegir el reto.
3. «Watch your savings add up» — inicio con el ahorro estimado.
4. «Log an order in one tap» — apuntar un pedido.
5. «Still order. Just less.» — progreso mes a mes.

Datos de ejemplo de un usuario de EE. UU.: 8 pedidos al mes de unos 37 $ (≈ 296 $/mes), reto de 5.
