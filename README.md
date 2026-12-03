# High Soft — Frontend Web (Highlife Spa & Bar)

Aplicación web desarrollada para la gestión integral de **Highlife Spa & Bar** (Medellín, Colombia).

Construida para eliminar el **solapamiento de citas** y unificar en una sola plataforma la agenda de especialistas, el seguimiento de clientes, las cotizaciones, las ventas y los reportes gerenciales.

## Funcionalidades principales

- **Agenda inteligente:** Creación, consulta, reprogramación y cambio de estado de citas validando disponibilidad de especialistas y evitando cruces de horario.
- **Dashboard analítico:** Gráficos de tendencias de ventas y servicios más cotizados con `Recharts`.
- **Reportes exportables:** Generación de comprobantes y reportes en **PDF** (`jsPDF` / `jspdf-autotable`) y **Excel** (`xlsx-js-style`).
- **Módulos administrativos:** Gestión de roles/permisos, usuarios, empleados, turnos, novedades, clientes, servicios, categorías, cotizaciones y ventas.
- **Diseño responsivo:** Optimizado para escritorio y dispositivos móviles.

## Stack tecnológico

- **Core:** React 18 + TypeScript + Vite
- **UI & Estilos:** Radix UI, Tailwind CSS, Lucide React, Sonner
- **Formularios & Fechas:** React Hook Form, React Day Picker
- **Gráficos & Exportación:** Recharts, jsPDF, xlsx-js-style
- **Servicios:** Firebase

## Instalación y ejecución local

```bash
# 1. Clonar el repositorio
git clone https://github.com/Danielducati/frontend-highsoft-sena.git
cd frontend-highsoft-sena

# 2. Instalar dependencias
npm install

# 3. Iniciar servidor de desarrollo
npm run dev
```

## Documentación incluida
- `Manual_Tecnico_HIGHSOFT_v5.docx (2).pdf`
- `Operación del sistema High Life Spa and Bar.pdf`

## Autores
- **Daniel Jaramillo Barrera**
- **Diego Alejandro Ríos Mira**
- **Samuel González Pérez**
