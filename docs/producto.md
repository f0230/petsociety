# Producto y experiencia de usuario

## Objetivo

Ofrecer a los dueños de mascotas un club de beneficios con red social integrada que incremente la retención mediante contenidos, perks exclusivos y servicios gestionados desde una sola app.

## Personas clave

1. **Dueño de mascota (Suscriptor)**
   - Busca ahorrar en servicios de su mascota y compartir momentos.
   - Necesita onboarding sencillo, feed seguro y gestión transparente de la suscripción.

2. **Comercio partner**
   - Desea captar nuevos clientes mediante beneficios exclusivos.
   - Requiere herramienta web simple para validar canjes y consultar métricas.

## Flujo principal del usuario

1. **Onboarding**
   - Registro con email o social login.
   - Crear primera mascota (nombre, raza, foto, cumpleaños).
   - Seleccionar plan mensual o anual.
   - Checkout con Stripe o MercadoPago.
   - Confirmación automática vía webhook → redirección al dashboard.

2. **Dashboard**
   - Tarjetas de mascotas activas con acceso a perfil.
   - Estado de suscripción y próximo cobro.
   - Accesos directos a feed y catálogo de beneficios.

3. **Feed social**
   - Publicar fotos o videos con texto corto (< 200 caracteres).
   - Dar “like” y comentar publicaciones.
   - Seguir a otros usuarios y ver feed combinado (general + seguidos).
   - Push notification al recibir interacción.

4. **Beneficios**
   - Catálogo filtrado por categoría (veterinarias, grooming, petshops, etc.).
   - Detalle del beneficio con condiciones y botón “Canjear”.
   - Generación de código QR único con expiración 10 min o hasta redención.
   - Comercio valida el QR desde portal partner.

5. **Gestión de cuenta**
   - Agregar o quitar mascotas (ajusta costo de plan si aplica).
   - Actualizar método de pago.
   - Cancelar o pausar plan con confirmación y encuesta opcional.

## Métricas y analytics

- Eventos clave: `signup_completed`, `first_pet_added`, `subscription_activated`, `first_post_published`, `benefit_redeemed`.
- Embudos: conversión onboarding → activación → retención mensual → referidos.
- Cohorts: usuarios activos por tipo de plan, tasa de redención de beneficios.

## Contenido generado por usuarios

- Moderación básica mediante reportes (`reports`).
- Filtros de lenguaje inapropiado aplicados en Edge Function antes de publicar (fase futura).
- Política de privacidad y términos visibles durante onboarding.

## Notificaciones

- Push con Expo Notifications para interacciones sociales y recordatorios de redención.
- Emails transaccionales (Resend/SendGrid) para confirmación de suscripción y recuperación de cuenta.

## Portal Partner (MVP)

- Login con Supabase Auth asignando rol `partner`.
- Escáner de QR (usando cámara del navegador o input manual).
- Vista de historial de canjes con filtros por fecha.
- Módulo opcional futuro: métricas de conversión y edición de beneficios.

## Roadmap resumido

| Fase | Focus | Hitos |
|------|-------|-------|
| F1 | Base funcional | Registro, mascota inicial, suscripción activa |
| F2 | Beneficios | Catálogo, generación de QR, portal partner básico |
| F3 | Social | Feed, likes, comentarios, notificaciones push básicas |
| F4 | UX & Retención | Emails, mejoras de flujo, analytics integrados |
| F5 | Escalabilidad | Portal partner extendido, features avanzadas |

## Dependencias externas

- Stripe / MercadoPago para pagos recurrentes.
- Expo services para build y notificaciones.
- Mixpanel/PostHog para analytics.
- Sentry para monitoreo.

## Riesgos y mitigaciones

| Riesgo | Mitigación |
|--------|------------|
| Rechazo de suscripciones | Mensajes claros de error + reintentos guiados, fallback a otro proveedor |
| Contenido inapropiado | Reportes y moderación manual inicial, escalable a IA moderación |
| Fraude en canjes | QR con TTL corto, validación server-side y registro de partner |
| Pérdida de datos | Backups automáticos de Supabase y monitoreo de fallos |

## Expansiones futuras

- Integración con seguros de mascotas.
- Gamificación con badges y rankings.
- Chat entre dueños o veterinarios.
- IA para recordatorios de salud (vacunas, medicamentos).
