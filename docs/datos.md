# Modelo de datos y seguridad

## Tablas principales

| Tabla | Propósito | Campos clave |
|-------|-----------|--------------|
| `profiles` | Datos del usuario, plan activo, tokens push | `id (uuid)`, `email`, `full_name`, `plan_id`, `push_token` |
| `pets` | Mascotas registradas por usuario | `id`, `owner_id`, `name`, `breed`, `birthdate`, `photo_url` |
| `plans` | Planes base con precios y beneficios | `id`, `name`, `price_monthly`, `price_yearly`, `benefit_ids` |
| `subscriptions` | Suscripciones activas y período | `id`, `profile_id`, `plan_id`, `status`, `current_period_start`, `current_period_end`, `provider_subscription_id` |
| `benefits` | Beneficios disponibles | `id`, `title`, `description`, `partner_id`, `category`, `is_active` |
| `partners` | Comercios validados | `id`, `name`, `contact_email`, `portal_role` |
| `benefit_redemptions` | Historial de canjes | `id`, `benefit_id`, `profile_id`, `pet_id`, `qr_code`, `expires_at`, `redeemed_at`, `validated_by` |
| `posts` | Contenido del feed social | `id`, `profile_id`, `media_url`, `media_type`, `caption`, `is_public`, `created_at` |
| `post_likes` | Reacciones | `post_id`, `profile_id`, `created_at` |
| `post_comments` | Comentarios | `id`, `post_id`, `profile_id`, `body`, `created_at` |
| `followers` | Relaciones entre usuarios | `follower_id`, `followed_id`, `created_at` |
| `reports` | Reportes de moderación | `id`, `post_id`, `reporter_id`, `reason`, `status` |
| `webhook_events` | Registro de webhooks de pagos | `id`, `provider`, `event_type`, `payload`, `received_at` |

## Relaciones clave

- `profiles` 1—N `pets`
- `profiles` 1—N `subscriptions`
- `profiles` N—N `benefits` a través de `benefit_redemptions`
- `profiles` N—N `profiles` a través de `followers`
- `posts` 1—N `post_comments`
- `posts` N—N `profiles` a través de `post_likes`

## Políticas RLS

### Tabla `profiles`

- **select**: el usuario solo puede leer su propio perfil (`auth.uid() = id`).
- **update**: restringido al mismo usuario; campos sensibles (plan) actualizados vía Edge Function tras pago.

### Tabla `pets`

- **select / insert / update / delete**: permitido cuando `owner_id = auth.uid()`.

### Tabla `benefit_redemptions`

- **insert**: permitido a través de Edge Function `create_redemption` con clave de servicio.
- **select**: usuarios pueden ver sus propios canjes (`profile_id = auth.uid()`); partners pueden ver canjes de beneficios que gestionan (`partner_id` asociado al `benefit_id`).
- **update**: solo `validate_redemption` marca `redeemed_at` y `validated_by`.

### Tabla `posts`

- **select**:
  - Post públicos (`is_public = true`).
  - Post privados visibles solo para seguidores aprobados (validación en Edge Function / vista materializada).
- **insert / update / delete**: propietario del post (`profile_id = auth.uid()`).

### Tabla `followers`

- **insert**: permitido para el usuario autenticado (`follower_id = auth.uid()`).
- **delete**: el seguidor puede dejar de seguir (`follower_id = auth.uid()`).
- **select**: ambos perfiles relacionados pueden consultar la relación.

## Índices sugeridos

- `pets_owner_id_idx`
- `subscriptions_profile_id_status_idx`
- `benefit_redemptions_qr_code_idx`
- `posts_created_at_idx`
- `post_likes_post_id_profile_id_idx`
- `post_comments_post_id_created_at_idx`
- `followers_follower_id_followed_id_idx`

## Eventos y triggers

- Trigger en `benefit_redemptions` para expirar códigos (`expires_at < now()`).
- Trigger en `reports` para escalar casos graves a moderación (enviar email via Edge Function).
- Trigger en `subscriptions` para emitir evento a analytics al activarse (`subscription_activated`).

## Backups y migraciones

- Usar Supabase Migrations para versionar cambios en tablas y políticas.
- Configurar backups diarios automáticos en Postgres de Supabase.
- Mantener un `schema.prisma` opcional si se desea introspección con herramientas externas.
