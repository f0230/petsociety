# PetSociety — MVP 2025

PetSociety es una aplicación móvil que combina un club de beneficios por suscripción con una red social para dueños de mascotas. Este repositorio contiene la documentación técnica inicial para construir el MVP estable previsto para 2025.

## Contenido

- [Visión](#visión)
- [Características clave del MVP](#características-clave-del-mvp)
- [Arquitectura de alto nivel](#arquitectura-de-alto-nivel)
- [Roadmap por fases](#roadmap-por-fases)
- [Documentación adicional](#documentación-adicional)

## Visión

> "PetSociety ayuda a los dueños de mascotas a descubrir beneficios exclusivos, gestionar sus suscripciones y compartir la vida de sus mascotas en una comunidad segura y amigable."

## Características clave del MVP

1. **Onboarding completo**: registro con email o login social, creación de la primera mascota, selección de plan mensual o anual y activación por pago recurrente.
2. **Dashboard de suscriptor**: visualización de mascotas activas, estado de suscripción, próximo cobro, acceso a beneficios y al feed social.
3. **Feed social**: publicación de fotos o videos, reacciones y comentarios en tiempo real, seguimiento de otros usuarios y notificaciones básicas.
4. **Beneficios y redenciones**: catálogo de comercios, generación de códigos QR únicos con expiración corta y validación en un portal web para partners.
5. **Gestión de cuenta**: agregar o quitar mascotas, actualizar método de pago, cancelar o pausar plan.

## Arquitectura de alto nivel

La solución se apoya en un frontend móvil construido con React Native (Expo) y un backend serverless sobre Supabase. Los pagos recurrentes se manejan con Stripe o MercadoPago mediante webhooks y Edge Functions.

```
React Native (Expo) ↔ Supabase (Auth, Postgres, Storage, Realtime)
                           ↕
                 Edge Functions (pagos, notificaciones, QR)
                           ↕
                   Stripe / MercadoPago, Resend/SendGrid
```

Para más detalles de la arquitectura, revisa [docs/arquitectura.md](docs/arquitectura.md).

## Roadmap por fases

| Fase | Objetivo | Entregable principal |
|------|----------|----------------------|
| F1   | Base funcional | Registro, mascotas y suscripción activa |
| F2   | Beneficios y QR | Catálogo, redención y validación web |
| F3   | Feed social | Posts, likes, comentarios |
| F4   | Notificaciones y UX | Push, emails, analytics |
| F5   | Portal Partner | Web de validación y gestión |

## Documentación adicional

- [docs/arquitectura.md](docs/arquitectura.md) — Detalle técnico del stack, módulos y consideraciones de seguridad.
- [docs/datos.md](docs/datos.md) — Modelado de datos y políticas RLS.
- [docs/producto.md](docs/producto.md) — Experiencia de usuario, flujos y roadmap.

> _Esta documentación es el punto de partida para coordinar equipos de producto, diseño e ingeniería rumbo al MVP._
