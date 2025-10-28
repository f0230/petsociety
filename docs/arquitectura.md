# Arquitectura técnica

## Stack del MVP

| Capa | Tecnología | Rol principal |
|------|------------|---------------|
| Aplicación móvil | React Native (Expo) + NativeWind | Experiencia principal del usuario |
| Estado remoto | TanStack React Query | Capa de sincronización y caching de datos |
| Formularios | React Hook Form + Zod | Validación y control de formularios |
| Backend-as-a-Service | Supabase (Auth, Postgres, Storage, Realtime) | Autenticación, base de datos y eventos en tiempo real |
| Edge Functions | Supabase Edge Functions (TypeScript) | Lógica sensible: pagos, QR, notificaciones |
| Pagos | Stripe o MercadoPago | Suscripciones recurrentes, portal de pago |
| Emails | Resend o SendGrid | Comunicaciones transaccionales |
| Analytics | Mixpanel o PostHog | Seguimiento de embudos y retención |
| Observabilidad | Sentry | Monitoreo de errores |

## Componentes principales

1. **App móvil (Expo)**
   - Maneja onboarding, dashboard, feed social y módulo de beneficios.
   - Se comunica con Supabase vía SDK y Edge Functions firmadas.
   - Usa Expo Notifications para push, Mixpanel/PostHog para analytics y Sentry para errores.

2. **Supabase**
   - Provee autenticación (email/social) y almacenamiento seguro de datos.
   - Las políticas Row Level Security (RLS) limitan el acceso según `auth.uid()`.
   - Storage almacena fotos y videos de mascotas y publicaciones.
   - Realtime sincroniza feed social, likes y comentarios.

3. **Edge Functions**
   - Procesamiento de webhooks de pagos (`on_webhook_payment`).
   - Generación y validación de redenciones (`create_redemption`, `validate_redemption`).
   - Envío de notificaciones push (`send_push`).
   - Integración con servicios externos (emails, analytics server-side).

4. **Portal Partner (Next.js)**
   - Autenticación con Supabase.
   - Interfaz ligera para validar QR y consultar historial de redenciones.
   - Permite gestionar información básica del comercio y ver métricas.

## Integración de pagos

1. **Checkout**
   - El usuario selecciona plan (mensual o anual) y se redirige a Stripe/MercadoPago para aprobar la suscripción.
   - Al completar el flujo, el proveedor envía un webhook a la Edge Function `on_webhook_payment`.

2. **Edge Function `on_webhook_payment`**
   - Verifica la firma del webhook.
   - Registra el evento en `webhook_events`.
   - Actualiza `subscriptions` con el estado y período.
   - Emite evento de `subscription_activated` a analytics y push/email de confirmación.

3. **Gestión de métodos de pago**
   - Enlace directo al portal del proveedor (Stripe Billing Portal / MP Preapproval management).
   - Callback a Supabase para reflejar cambios relevantes (p. ej. cancelaciones).

## Seguridad

- **RLS estricta**: todas las tablas relevantes tienen políticas que restringen lectura/escritura por `auth.uid()` o roles específicos (partners).
- **Tokens temporales**: los códigos QR generados caducan a los 10 minutos o tras redención exitosa.
- **Edge Functions firmadas**: se exponen mediante claves de servicio y validan JWT del usuario.
- **Storage protegido**: buckets privados con políticas de acceso mediante URLs firmadas.
- **Observabilidad**: logs centralizados en Supabase + Sentry para stack traces.

## Diagrama lógico

```
[Mobile App]
   |-- Supabase Auth
   |-- Supabase Realtime (Feed)
   |-- Edge Functions (Pagos, QR, Push)
          |-- Stripe / MercadoPago
          |-- Resend / SendGrid
          |-- Expo Push Service
[Portal Partner]
   |-- Supabase Auth (partner role)
   |-- Edge Function validate_redemption
```

## Consideraciones futuras

- Automatizar pruebas end-to-end con Maestro o Detox.
- Desplegar Portal Partner en Vercel y Edge Functions vía Supabase CLI.
- Introducir feature flags para experimentación (ej. ConfigCat).
