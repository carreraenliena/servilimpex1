# Design

## Reference

Inspirado en [Dust 'Til Dawn](https://dusttildawn.ca/): empresa canadiense de limpieza comercial. Lo que funciona en ese sitio: color amarillo comprometido y presente, foto real del equipo en el hero, teléfono siempre visible, trust signals inmediatos, tipografía bold y directa, CTA repetido. Adaptado al contexto mexicano de Servilimpex: más cercano, menos agresivo, con navy como color base.

## Color

Estrategia: **Committed** — el navy oscuro domina la superficie, el ámbar/oro lleva el 30–40% como color activo (CTAs, énfasis, acentos). No restrained.

```css
:root {
  /* Navy: base de toda la UI */
  --color-navy:       oklch(28% 0.07 250);   /* ~#1a355f */
  --color-navy-deep:  oklch(20% 0.06 250);   /* ~#0f2040 */
  --color-navy-mid:   oklch(35% 0.07 250);   /* hover states */

  /* Ámbar/oro: el color activo — CTAs, iconos, énfasis */
  --color-amber:      oklch(78% 0.17 75);    /* ~#ffc100 vibrante */
  --color-amber-deep: oklch(72% 0.16 75);    /* hover del ámbar */

  /* Neutros tintados al navy (nunca #fff ni #000 puros) */
  --color-surface:    oklch(99% 0.005 250);  /* fondo blanco tintado */
  --color-surface-alt:oklch(97% 0.008 250);  /* secciones alternas */
  --color-border:     oklch(90% 0.01 250);   /* bordes suaves */
  --color-ink-strong: oklch(22% 0.05 250);   /* texto principal oscuro */
  --color-ink-mid:    oklch(42% 0.04 250);   /* texto secundario */
  --color-ink-soft:   oklch(62% 0.03 250);   /* texto terciario/placeholders */

  /* Sobre fondos oscuros (hero, footer, CTA sections) */
  --color-on-dark:        oklch(97% 0.005 250);  /* texto principal */
  --color-on-dark-muted:  oklch(78% 0.015 250);  /* texto secundario */
}
```

Tema: **dark hero, light content sections**. El hero y el footer son navy profundo. Las secciones de contenido son blancas tintadas. La sección de CTA final vuelve a navy.

## Typography

Font única: **Poppins** (Google Fonts). Poppins 800 para H1, 700 para H2/H3, 600 para labels y botones, 400 para body.

No mezclar con Open Sans en nuevos componentes. Migrar progresivamente.

```css
:root {
  --font-display: 'Poppins', sans-serif;

  /* Escala modular × 1.333 (perfect fourth) */
  --text-xs:   0.75rem;   /* 12px — labels, tags */
  --text-sm:   0.875rem;  /* 14px — meta, captions */
  --text-base: 1rem;      /* 16px — body */
  --text-lg:   1.125rem;  /* 18px — body destacado */
  --text-xl:   1.333rem;  /* ~21px — H4 */
  --text-2xl:  1.777rem;  /* ~28px — H3 */
  --text-3xl:  2.369rem;  /* ~38px — H2 */
  --text-4xl:  clamp(2.4rem, 5vw, 3.25rem); /* H1 hero */

  --leading-tight:  1.2;
  --leading-snug:   1.4;
  --leading-body:   1.65;

  --measure: 65ch; /* ancho máximo de cuerpo de texto */
}
```

**Reglas de jerarquía:**
- H1 hero: Poppins 800, clamp(2.4rem, 5vw, 3.25rem), color blanco, sin uppercase
- H2 secciones: Poppins 700, ~2.4rem, color navy o blanco según fondo
- Labels de sección: Poppins 700, 0.75rem, uppercase, letter-spacing 0.12em, color ámbar
- Botones: Poppins 600, 0.95rem, sin uppercase
- Body: Poppins 400, 1rem, color ink-mid sobre fondos claros, on-dark-muted sobre fondos oscuros

## Spacing

Sistema 4px base:

```css
:root {
  --space-1:  4px;
  --space-2:  8px;
  --space-3:  12px;
  --space-4:  16px;
  --space-6:  24px;
  --space-8:  32px;
  --space-10: 40px;
  --space-12: 48px;
  --space-16: 64px;
  --space-20: 80px;
  --space-24: 96px;

  --section-gap: clamp(60px, 8vw, 96px);
  --container-max: 1200px;
  --container-pad: clamp(16px, 4vw, 48px);
}
```

Padding de secciones varía deliberadamente: hero tiene más espacio vertical que secciones de contenido. Nunca padding uniforme en todo.

## Elevation & Surfaces

Sin glassmorphism. Sin blur decorativo.

```css
:root {
  --shadow-sm: 0 1px 3px oklch(0% 0 0 / 0.08);
  --shadow-md: 0 4px 16px oklch(0% 0 0 / 0.10);
  --shadow-lg: 0 10px 40px oklch(0% 0 0 / 0.13);
}
```

- Cards de servicios: border 1px `--color-border` + `--shadow-sm` en reposo. `--shadow-md` en hover. Sin side-stripe borders.
- Form card: `--shadow-lg` para destacarlo del fondo navy.
- Hero: foto full-bleed con overlay navy, sin glassmorphism.

## Components

### Hero (patrón Dust 'Til Dawn adaptado)

- Fondo: foto full-bleed de espacio limpio o equipo trabajando, con overlay `oklch(20% 0.06 250 / 0.72)`
- Layout dos columnas: texto a la izquierda (60%), foto del equipo a la derecha (40%) sin overlay
- Badge de confianza inmediato: "Certificados REPSE · Desde 2007"
- H1: blanco, Poppins 800, max 560px ancho
- Énfasis en H1: palabra en ámbar, no gradient
- Subtítulo: `--color-on-dark-muted`
- CTA primario: ámbar sólido, texto navy-deep
- CTA secundario: outline blanco semi-transparente
- Trust pills: checkmarks + atributos clave (Certificados REPSE, Respuesta 24h, Personal verificado)
- Stats: 3–4 números reales, separador horizontal sutil, ámbar para los números
- Teléfono visible en header siempre

### Botones

```css
.btn-primary {
  background: var(--color-amber);
  color: var(--color-navy-deep);
  border: 2px solid var(--color-amber);
  border-radius: 8px;
  font: 600 0.95rem var(--font-display);
  padding: 13px 28px;
}
.btn-primary:hover {
  background: var(--color-amber-deep);
  transform: translateY(-2px);
  box-shadow: 0 6px 20px oklch(78% 0.17 75 / 0.35);
}
```

### Cards de servicios

Sin side-stripe. Hover: elevar con shadow, cambiar border a ámbar completo (no solo izquierdo).

```css
.service-card { border: 1px solid var(--color-border); border-radius: 16px; padding: 36px 30px; }
.service-card:hover { border-color: var(--color-amber); box-shadow: var(--shadow-lg); transform: translateY(-4px); }
```

Ícono del servicio: fondo ámbar al 12%, sin color en el SVG propio (heredar navy).

### Trust bar

Fondo ámbar sólido, texto navy-deep. Iconos navy. No usar grises aquí.

### Testimonials

Cards blancas, sombra ligera. Sin avatar con gradiente — iniciales sobre fondo navy sólido (no gradiente). Estrellas en ámbar.

## Motion

```css
:root { --ease-out-quart: cubic-bezier(0.25, 1, 0.5, 1); --duration-fast: 200ms; --duration-base: 250ms; }
```

- Hover de cards: `transform translateY(-4px)`, `--duration-base`, `--ease-out-quart`
- Hover de botones: `translateY(-2px)`, `--duration-fast`
- No animar propiedades de layout
- Respetar `prefers-reduced-motion`

## Photography

**Patrón clave de Dust 'Til Dawn a replicar:** foto real del equipo de limpieza en acción, no stock genérico. Persona sonriendo con equipamiento real (guantes, spray, mop). Fondo: espacio de oficina o condominio limpio y moderno.

En el hero: foto a la derecha, persona mirando hacia el centro de la pantalla. La presencia humana genera más conversión que cualquier ilustración o mockup.

## Layout patterns

- **Hero:** 2 columnas asimétricas en desktop (texto 55% / foto 45%), 1 columna en mobile (foto arriba, texto abajo)
- **Servicios:** grid 3 columnas en desktop, 2 en tablet, 1 en mobile. Sin grid de cards idénticas: variar tamaño o destacar uno.
- **About:** 2 columnas simétricas (foto + texto)
- **CTA final:** 2 columnas (texto/contacto + form card), fondo navy
- Nunca anidar cards dentro de cards
