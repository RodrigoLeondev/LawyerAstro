# 🌱 Laura Ponce - Abogada Ambiental

**Versión 1.0.0** | Sitio web profesional para Laura Ponce Allende, abogada especializada en Derecho Ambiental

## 🎯 Descripción del Proyecto

Landing page moderna y responsive que presenta los servicios legales especializados en derecho ambiental, diseñada para transmitir profesionalismo y compromiso con la protección del medio ambiente.

## ✨ Características Principales

### 🖥️ **Diseño Responsive**

- **Desktop, Tablet y Mobile** completamente optimizados
- **Menú hamburguesa** funcional para dispositivos móviles
- **Navegación suave** entre secciones con anchors
- **Back-to-top button** con animaciones

### 🏠 **Secciones Implementadas**

#### **Hero Section**

- Presentación principal con call-to-action
- Botones de navegación a servicios y about
- Diseño impactante con gradientes

#### **About / Quién Soy**

- Presentación personal con fotografía profesional
- Contenido dinámico desde archivos Markdown
- Tarjetas de experiencia, especialización y compromiso
- Badge de "10+ años de experiencia"

#### **Servicios Legales**

- **6 servicios especializados**:
  1. **Cumplimiento Normativo** - Regulaciones ambientales
  2. **Permisos y Licencias** - Trámites ambientales
  3. **Desarrollo Sostenible** - Prácticas sustentables
  4. **Gestión de Recursos** - Recursos hídricos y residuos
  5. **Protección de Ecosistemas** - Defensa de áreas naturales
  6. **Litigio Ambiental** - Controversias legales

#### **Footer Completo**

- Información de contacto
- Redes sociales (Facebook, Instagram, LinkedIn, Email)
- Aviso de privacidad
- Branding consistente

### 🎨 **Sistema de Design**

#### **Paleta de Colores**

- **Verde principal**: `#2d5016` (profesional y ambiental)
- **Verde secundario**: `#1a3009` (hover states)
- **Verde claro**: `#e8f5e8` (backgrounds suaves)
- **Texto**: `#333` / `#666` (jerarquía tipográfica)

#### **Iconografía**

- **Lucide Icons** para consistencia visual
- Iconos temáticos relacionados con derecho ambiental
- Diseño minimalista y profesional

## 🛠️ Stack Tecnológico

### **Frontend Framework**

- **[Astro.js](https://astro.build)** - Framework web moderno
- **TypeScript** - Tipado estático
- **CSS Modules** - Estilos encapsulados

### **Bibliotecas y Herramientas**

- **[Lucide Icons](https://lucide.dev)** - Iconografía
- **CSS Grid & Flexbox** - Layout responsive
- **Smooth scroll** - Navegación fluida

### **Arquitectura de Componentes**

```
src/
├── components/
│   ├── Header.astro          # Navegación principal + menú hamburguesa
│   ├── HeroSection.astro     # Sección hero con CTA
│   ├── About.astro           # Presentación personal
│   ├── Services.astro        # Servicios legales
│   ├── Footer.astro          # Footer con redes sociales
│   ├── ui/
│   │   ├── ButtonSection.astro   # Botones reutilizables
│   │   ├── ButtonTop.astro       # Back-to-top functionality
│   │   ├── CardAbout.astro       # Tarjetas de experiencia
│   │   └── CardServices.astro    # Tarjetas de servicios
│   └── styles/
│       ├── Header.module.css
│       ├── HeroSection.module.css
│       ├── About.module.css
│       ├── Services.module.css
│       └── Footer.module.css
├── content/
│   └── about.md              # Contenido dinámico Markdown
├── layouts/
│   └── Layout.astro          # Layout principal + media queries
└── pages/
    └── index.astro           # Página principal
```

## 🚀 Instalación y Desarrollo

### **Prerrequisitos**

- Node.js 18+
- npm o yarn

### **Comandos Disponibles**

```bash
# Instalar dependencias
npm install

# Servidor de desarrollo
npm run dev
# ➜ Local: http://localhost:4321

# Servidor de desarrollo (acceso público)
npm run dev -- --host 0.0.0.0
# Para compartir en red local

# Build de producción
npm run build

# Preview del build
npm run preview

# Comandos de Astro
npm run astro add [integration]
npm run astro check
```

### **Desarrollo Local**

```bash
git clone [repo-url]
cd laura-ponce
npm install
npm run dev
```

## 📱 Responsive Breakpoints

```css
/* Mobile pequeño */
@media (max-width: 480px) {
  ...;
}

/* Mobile */
@media (max-width: 768px) {
  ...;
}

/* Tablet */
@media (max-width: 1024px) {
  ...;
}

/* Desktop */
@media (min-width: 1025px) {
  ...;
}

/* Desktop grande */
@media (min-width: 1600px) {
  ...;
}
```

## 🌐 Funcionalidades Avanzadas

### **Navegación Inteligente**

- **Smooth scroll** automático
- **Scroll-margin-top** ajustable para header sticky
- **Menú móvil** con auto-cierre al navegar

### **Optimizaciones de Performance**

- **CSS Modules** para estilos scoped
- **Componentes Astro** para mejor performance
- **Lazy loading** implícito de componentes

### **Accesibilidad**

- **Aria-labels** en todos los botones
- **Alt text** descriptivo en imágenes
- **Reduced motion** support
- **Keyboard navigation** friendly

## 🎨 Contenido y SEO

### **Contenido Dinámico**

- **Markdown support** para fácil edición
- **Frontmatter** para metadatos
- **Compilación automática** de contenido

### **SEO Ready**

- Meta tags optimizados
- Structured data preparado
- URLs amigables
- Performance optimizado

## 🚢 Deployment

### **Opciones de Deploy**

- **Netlify** (recomendado)
- **Vercel**
- **GitHub Pages**
- **Servidor propio**

```bash
# Build para producción
npm run build
# Genera carpeta dist/ lista para deploy
```

## 📋 Roadmap - Futuras Versiones

### **v1.1.0 (Próxima)**

- [ ] Sección de contacto con formulario
- [ ] Testimonios de clientes
- [ ] Optimizaciones SEO avanzadas

## 🤝 Contribución

Este proyecto fue desarrollado como solución especializada para servicios legales ambientales.

### **Estructura de Commits**

```
🌱 feat: nueva funcionalidad
🐛 fix: corrección de bugs
💄 style: cambios de diseño
📝 docs: documentación
♻️ refactor: refactoring de código
```

---

## 📄 Licencia

© 2025 Laura Ponce - Derecho Ambiental. Todos los derechos reservados.

---

### 🏷️ Versión Actual: v1.0.0

**Estado**: Producción  
**Última actualización**: 28 de octubre de 2025
