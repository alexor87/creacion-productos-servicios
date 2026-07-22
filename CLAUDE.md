# CLAUDE.md — Creación de Productos y Servicios (Bold POS)

## Qué es este proyecto
Prototipo mobile "Creación de Productos y Servicios" del POS de Bold.
Objetivo: pruebas de usabilidad en calle y con stakeholders. Debe sentirse
funcional y real; el estado persiste durante la sesión.

Base duplicada desde `productos-y-servicios`
(github.com/camilodiaz-ux-bold/productos-y-servicios), que a su vez derivó de
`cobro-productos-servicios`. El flujo actual de la base (home → tus-productos
→ create-product → product-detail → cobro completo) queda como referencia
funcional; el flujo nuevo de "creación" está PENDIENTE de especificación y se
construirá recombinando los componentes y patrones existentes (sin nuevos
exports de Figma).

## Stack técnico
- React 19 + TypeScript + Vite 8
- Tailwind CSS v4 (plugin @tailwindcss/vite, sin tailwind.config.js)
- Persistencia: estado en React (migrar a localStorage donde aplique)
- Fuente: Montserrat vía Google Fonts (cargada en index.html)
- canvas-confetti (celebración al crear el primer producto)

## Origen del código
Portado desde un export de Figma Make. El código de `src/imports/` es
generado por máquina (posiciones absolutas, SVGs inline, nombres de fuente
tipo `font-['Montserrat:Bold']`). NO editar a mano los archivos de imports;
son la fuente visual pixel-perfect de cada frame.

## Estructura
- `src/app/App.tsx` → routing por estado (union type AppScreen) y toda la lógica
- `src/imports/` → frames de Figma Make (SVGs, PNGs). No tocar a mano.
- `src/styles/tokens.css` → tokens de Merlin (fuente de verdad de diseño)
- `src/styles/fonts.css` → aliases de fuente de Figma Make
- `src/styles/theme.css` → theme de Figma Make (shadcn, no se usa activamente)
- `docs/MERLIN-SYSTEM.md` → referencia completa del design system

## Pantallas de la base (AppScreen en App.tsx)
home-payments → tus-productos → create-product → product-detail
→ cobro → cobro-productos → cobro-detalle → cobro-medios
→ cobro-captura → cobro-exitoso
(`home-productos` existe pero es inalcanzable; PieChart definido sin usar)

## Design System — Merlin v1.6.6
- Color primario Bold: #ff2947 (coral-100). NUNCA usar #E8194B (es el viejo)
- Hover CTA: #e4102e
- Azul títulos/labels: #121e6c
- Fuente siempre Montserrat, nunca system font
- Sombras siempre tintadas con el azul de marca: rgba(18,30,108,x)
- Referencia completa de tokens: docs/MERLIN-SYSTEM.md
- Preferir variables CSS de tokens.css sobre hardcodear colores

## Reglas críticas
- NO editar archivos en src/imports/ a mano (son generados)
- Pixel perfect: respetar los diseños; no inventar UI ni cambiar textos
- Pantallas nuevas: usar el patrón flex (header flex-none / contenido flex-1
  overflow-y-auto / bottom bar flex-none), no el layout absolute de los ports
- Mantener el flujo funcional; no romper la navegación por estado existente

## Comandos
- Dev: NODE_TLS_REJECT_UNAUTHORIZED=0 npm run dev
- (La variable SSL es por la red de Bold)
- Deploy: npm run deploy (gh-pages; requiere repo remoto configurado y
  que `base` en vite.config.ts coincida con el nombre del repo)
