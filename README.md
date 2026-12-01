# RESER — Turnos online para tu negocio

**Sitio:** [reseragend.com](https://reseragend.com)

![RESER](reser.jpg)

RESER es una plataforma SaaS de turnos y reservas online para peluquerías, barberías, centros de estética y cualquier negocio que trabaje con turnos. La desarrollé junto a un socio, de la idea al producto en producción.

> El código es privado. Este repositorio documenta el proyecto.

## ✨ Funcionalidades

- **Reserva desde un enlace público** (`reseragend.com/tu-negocio`): el cliente elige servicio, día y horario.
- **Confirmaciones y recordatorios automáticos por email** (Resend).
- **Panel del negocio** con la agenda completa y el estado de cada turno.
- **Integraciones** con WhatsApp y Google Calendar.
- **Planes Gratis y Pro** con cobro por Mercado Pago.
- **Varias sucursales** por negocio, con combos y promos.
- **Base de datos y autenticación** con Supabase, con Row Level Security para que cada negocio vea solo sus datos.

## 🛠️ Stack

React · TypeScript · Vite · Tailwind CSS · Supabase (PostgreSQL, Auth, RLS, Edge Functions) · Mercado Pago · Resend · Cloudflare Pages

## 👤 Mi rol

Co-fundador y desarrollador full stack: diseño del producto, desarrollo del frontend y del modelo de datos, integraciones y deploy.

## 🔧 Mis aportes

**59 de los 94 pull requests** integrados al proyecto son míos (noviembre y diciembre de 2026). Los principales:

- **Cobro de suscripciones con Mercado Pago**: plan mensual con débito automático y pagos únicos semestrales o anuales. El plan se activa solo y, si no se renueva, el negocio pasa a Gratis sin perder datos. El pago se verifica en el servidor contra la API de Mercado Pago, se controla el monto y se valida la firma del webhook.
- **Botón de arrepentimiento** (Resolución 424/2020): página pública con código de trámite, avisos por email y límite de pedidos por email y por hora en la base de datos.
- **Sucursales**: cada profesional pertenece a una sucursal y sus próximos turnos se mudan con él; servicios, combos y promos se eligen por sucursal; estadísticas por sucursal.
- **Combos y promos** (plan Pro), con su pestaña en el panel y en la página de reservas.
- **Seguridad y deploy**: headers de seguridad y Content Security Policy sin `unsafe-inline`, verificada en cada build; migración del hosting de Vercel a Cloudflare Pages.
- **SEO**: datos estructurados (SoftwareApplication, LocalBusiness, FAQ) y vista previa del enlace de cada negocio con su nombre y logo.
- **Rediseño de la interfaz**: más de 30 PRs sobre el panel (adaptado completo a celular), la portada con demo interactiva, la página de reserva, un calendario propio y las estadísticas con exportación a PDF.
