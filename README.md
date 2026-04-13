# copete.app v1

Base profesional de prueba para copete.app.

## Incluye

- Marketplace por comuna
- Tienda pública por slug
- Carrito y checkout
- Sugerencia de dirección con Google Places + ubicación actual
- Creación de pedido vía API segura
- Tracking cliente por token
- Vista repartidor por link con mapa y navegación
- Panel de boti: pedidos, productos, zonas y repartidores
- Panel superadmin: aprobación de botis + trial configurable

## Requisitos

1. Haber corrido `copete_app_schema_v1.sql`
2. Configurar variables de entorno usando `.env.example`
3. Crear al menos un usuario superadmin con:

```sql
select public.set_platform_role_by_email('tuemail@dominio.com', 'superadmin');
```

## Ejecutar

```bash
npm install
npm run dev
```

## Flujo recomendado inicial

1. Crear cuenta en `/login`
2. Registrar boti en `/registro`
3. Aprobar desde `/backoffice`
4. Cargar zonas, productos y repartidores en `/admin`
5. Compartir URL pública `/b/[slug]`

## Notas

- La creación pública del pedido se hace por API con `SUPABASE_SERVICE_ROLE_KEY`.
- El tracking del repartidor usa las funciones RPC del schema.
- El mapa usa Google Maps JS API. Para navegación del repartidor se abre Google Maps directo.
