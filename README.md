# Ahorra+ · Dashboard Financiero Independiente

Aplicación web independiente (sin dependencias externas, funciona online y offline) inspirada en Aorra para gestionar finanzas personales o compartidas en **COP**.

Todos los datos arrancan en **$0** listos para ingresar tus cuentas, tarjetas, créditos, deudas, ingresos quincenales y gastos reales.

## Funcionalidades
- **Ingresos quincenales (Q1 / Q2) e ingresos extras**
- **Saldos a la fecha por cuenta** con descuento automático al anotar gastos o abonos
- **Gastos diarios, quincenales y mensuales** identificados por nombre específico
- **Tarjetas de crédito** (cupo total, cupo disponible, deuda a la fecha, compras y abonos)
- **Créditos aprobados y otras deudas** (monto aprobado, deuda actual, cuota mensual, capital pagado)
- **Gráficas interactivas**: Ingresos vs Gastos, Gastos por categoría, Uso de tarjetas, Avance de créditos y **Proyección anual de 12 meses**
- **Historial mes a mes** persistente en `localStorage`
- **Equipo y permisos** (`Administrador`, `Editor`, `Solo lectura`) con auditoría por persona
- **Enlace compartible comprimido**, exportación/importación **JSON** y **CSV**, y opción integrada de **sincronización en tiempo real con Firebase Firestore**
- **Modo claro / oscuro** automático y manual
- Instalable como app móvil (**PWA**) desde Chrome/Safari ("Agregar a pantalla de inicio")

## Publicar gratis con un enlace permanente
1. **GitHub Pages**: sube esta carpeta a un repositorio y activa *Settings → Pages → Deploy from branch (`main`, `/` root)*.
2. **Firebase Hosting + Firestore**: ideal si varias personas van a editar el mismo tablero simultáneamente desde diferentes celulares/PCs en tiempo real.
3. **Uso local**: abre `index.html` directamente en cualquier navegador (no requiere servidor ni instalación).

> **Privacidad:** este repositorio no almacena ningún dato financiero. Todo se guarda localmente en tu navegador o en la base de datos Firebase que tú configures.
