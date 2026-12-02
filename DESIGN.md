# DESIGN.md · Sistema de diseño magIA

> Fuente de verdad: sistema de diseño **magIA** en Claude (https://claude.ai/artifact/2YD9KHBbSURSwhMDLiN3MK), construido a partir del *Kit de Marca magIA 1.0*.
> Versión del documento: 1.0 · 2 de diciembre de 2026.

## 0. Cómo leer este documento (instrucciones para Claude Code)

- Cada valor lleva una marca de origen:
  - **[Sistema]**: valor exacto del sistema de diseño. No lo cambies.
  - **[Derivado]**: escala para app calculada en proporción a partir del sistema, que está hecho a escala de diapositiva (1600×900). Úsalo en la app.
  - **[Propuesta]**: no existe en el sistema; se propone usando solo sus tokens. Puede ajustarse.
- Usa siempre las variables CSS de la sección 9; no escribas valores HEX sueltos en los componentes.
- Tema por defecto de la app: **oscuro** (`data-theme="oscuro"`). Tema claro opcional (`data-theme="claro"`).
- Si necesitas un color, tamaño o componente que no aparece aquí (por ejemplo, rojo de error o verde de éxito), **no lo inventes**: déjalo como `TODO` y pregunta.
- Interfaz en español de México. Escribe la marca siempre como **magIA**.

---

## 1. Principios de marca

1. Tecnología sin exceso ornamental.
2. Legibilidad primero.
3. Una idea protagonista por pantalla.
4. Datos comprensibles: unidades visibles, fuente y fecha; distinguir evidencia de interpretación.
5. Coherencia entre medios y formatos.

**Evitar:** degradados azul-morado, emojis decorativos, tarjetas con borde lateral de color, glow dominante, textos completos en mayúsculas (salvo etiquetas de 2–4 palabras), fuentes serif decorativas.

---

## 2. Colores

### 2.1 Tema oscuro · magIA Tech (por defecto)

| Token | HEX | Uso | Origen |
|---|---|---|---|
| `fondo` | `#081321` | Fondo de la app (base). | [Sistema] |
| `superficie` | `#0C1B31` | Tarjetas, paneles, encabezados de tabla, modales. | [Sistema] |
| `azul-hielo` | `#0C1B31` (= `superficie`) | Bloques tenues. El kit no lo define en oscuro. | [Sistema] |
| `texto` | `#FFFFFF` | Títulos y cuerpo. | [Sistema] |
| `texto-secundario` | `#A8BBD0` | Subtítulos, etiquetas de campo, notas, fuentes al pie. | [Sistema] |
| `azul-electrico` | `#246BFD` | Acento principal: botón primario, estados activos, bordes de tarjeta, filete. | [Sistema] |
| `cian` | `#12CDE0` | Acento complementario: enlaces, íconos, datos, conectores de diagramas. | [Sistema] |
| `cian-logo` | `#00F9FD` | Solo el logo y el anillo del avatar. Nunca en la interfaz. | [Sistema] |
| `sobre-acento` | `#FFFFFF` | Texto e íconos sobre `azul-electrico`. | [Sistema] |
| `borde` | `#246BFD` | Contorno de tarjetas y paneles (contorno luminoso). | [Sistema] |
| `filete` | `#246BFD` | Línea bajo el logo o encabezado de tarjeta. | [Sistema] |
| `divisor` | `rgba(168, 187, 208, 0.16)` | Líneas entre filas de tabla y separadores internos (el `borde` azul es demasiado fuerte para eso). | [Propuesta] |
| `resalte` | `rgba(36, 107, 253, 0.12)` | Hover de fila, opción seleccionada. | [Propuesta] |
| `pista` | `rgba(168, 187, 208, 0.24)` | Parte vacía de sliders y barras de progreso. | [Propuesta] |

### 2.2 Tema claro · magIA Clear (opcional)

| Token | HEX | Uso | Origen |
|---|---|---|---|
| `fondo` | `#F5F9FC` | Fondo de la app. | [Sistema] |
| `superficie` | `#FFFFFF` | Tarjetas, paneles, modales. | [Sistema] |
| `azul-hielo` | `#DBEAFE` | Bloques tenues, encabezado de tabla, chips. | [Sistema] |
| `texto` | `#14253E` | Títulos y cuerpo (azul profundo). | [Sistema] |
| `texto-secundario` | `#53677F` | Subtítulos, etiquetas de campo, notas. | [Sistema] |
| `azul-electrico` | `#246BFD` | Acento principal y color de acción. | [Sistema] |
| `cian` | `#12CDE0` | Solo líneas decorativas. **No** para texto, íconos ni nada con significado. | [Sistema] |
| `sobre-acento` | `#FFFFFF` | Texto sobre `azul-electrico`. | [Sistema] |
| `borde` | `#DBEAFE` | Contorno discreto de tarjetas. | [Sistema] |
| `filete` | `#246BFD` | Línea bajo el logo o encabezado. | [Sistema] |
| `divisor` | `#DBEAFE` | Líneas entre filas. | [Propuesta] |
| `resalte` | `#DBEAFE` | Hover de fila, opción seleccionada. | [Propuesta] |
| `pista` | `#DBEAFE` | Parte vacía de sliders. | [Propuesta] |

### 2.3 Reglas de contraste (no negociables)

| Combinación | Oscuro | Claro | Regla |
|---|---|---|---|
| `texto` sobre `fondo` / `superficie` | 18.7 / 17.3 | 14.6 / 15.4 | Libre. |
| `texto-secundario` sobre `fondo` / `superficie` | 9.5 / 8.8 | 5.5 / 5.8 | Libre. |
| `sobre-acento` sobre `azul-electrico` | 4.6 | 4.6 | Libre (botón primario). |
| `azul-electrico` como texto | 4.1 sobre `fondo` | 4.3 sobre `fondo`, 4.6 sobre `superficie` | En oscuro solo ≥24px o negrita ≥19px. Para enlaces en oscuro usa `cian`. |
| `cian` como texto | 9.6 | 1.8 | En claro está **prohibido** como texto o ícono. |
| `borde` claro sobre `superficie` | — | 1.2 | Decorativo. Los campos de formulario necesitan otro borde (ver 7.5). |

Cuando el color de acento cambia de tema, usa la clase/variable `--conexion`: `cian` en oscuro y `azul-electrico` en claro.

### 2.4 Colores pendientes (no inventar)

El sistema **no define** colores de estado: éxito, advertencia, error ni información. Si la app los necesita, marca `TODO: color de estado` y acompaña siempre el estado con un ícono y una palabra, nunca solo con color.

---

## 3. Tipografía

### 3.1 Familias [Sistema]

| Rol | Familia | Respaldo | Pesos |
|---|---|---|---|
| `titulos` | **Poppins** | "Aptos Display", system-ui, sans-serif | 400, 600, 700 |
| `texto` | **Inter** | Lato, Aptos, system-ui, sans-serif | Variable 100–900 (usa 400, 500, 600, 700) |
| `firma` | **Comfortaa** | Poppins, system-ui, sans-serif | Variable 300–700. **Solo** firmas, lema y créditos; nunca en la interfaz. |

Los archivos `.woff2` están en el sistema (`project/fonts/`). Para la app también puedes cargarlas desde Google Fonts.
Reglas: máximo dos familias por pantalla (Poppins + Inter); sin variaciones arbitrarias de peso; números de tablas y KPI con `font-variant-numeric: tabular-nums`.

### 3.2 Escala para app [Derivado]

| Estilo | Familia | Tamaño / interlineado | Peso | Uso |
|---|---|---|---|---|
| `display` | Poppins | 40px / 1.15 | 700 | Cifra protagonista de un KPI. |
| `h1` | Poppins | 32px / 1.2 | 700 | Título de pantalla (uno por pantalla). |
| `h2` | Poppins | 24px / 1.25 | 600 | Título de sección. |
| `h3` | Poppins | 20px / 1.3 | 600 | Título de tarjeta. |
| `cuerpo` | Inter | 16px / 1.5 | 400 | Texto general. |
| `cuerpo-sm` | Inter | 14px / 1.45 | 400 | Texto secundario, ayuda de campos. |
| `tabla` | Inter | 14px / 1.4 | 400 | Celdas de tabla. |
| `tabla-encabezado` | Inter | 13px / 1.3 | 600 | Encabezados de columna (mayúscula inicial, no todo en mayúsculas). |
| `boton` | Inter | 15px / 1 | 600 | Texto de botones. |
| `etiqueta` | Inter | 12px / 1.2 | 700, `letter-spacing: 0.02em` | Chips tipo “EVIDENCIA → ACCIÓN” (única excepción a las mayúsculas). |
| `nota` | Inter | 12px / 1.35 | 400 | Fuente y fecha al pie de datos. Piso mínimo absoluto. |

### 3.3 Escala de diapositiva 16:9 (referencia) [Sistema]

| Estilo | Tamaño (lienzo 1280×720) | Equivale a | Peso |
|---|---|---|---|
| `titular` | 48px | 36 pt | Poppins 700 |
| `titular-min` | 37px | 28 pt | Poppins 700 |
| `subtitulo` | 32px | 24 pt | Poppins 600 |
| `subtitulo-min` | 24px | 18 pt | Poppins 600 |
| `cuerpo-grande` | 29px | 22 pt | Inter 400 |
| `cuerpo` | 21px | 16 pt | Inter 400 |
| `tabla` | 19px | 14 pt | Inter 400 |
| `tabla-min` | 16px | 12 pt | Inter 400 |
| `firma-nombre` | 32px | — | Comfortaa 500 |
| `firma-descriptor` | 18px | — | Comfortaa 400 |
| `lema` | 40px | — | Comfortaa 400 |

---

## 4. Espaciado

### 4.1 Escala para app [Derivado], base 4px

| Token | Valor | Uso |
|---|---|---|
| `esp-1` | 4px | Ícono–texto muy pegado, separación interna mínima. |
| `esp-2` | 8px | Entre elementos de un control (ícono y etiqueta). |
| `esp-3` | 12px | Relleno de celdas de tabla (vertical). |
| `esp-4` | 16px | Relleno de celdas (horizontal), separación entre campos. |
| `esp-5` | 24px | Relleno interior de tarjeta. |
| `esp-6` | 32px | Separación entre tarjetas y secciones; margen de página en escritorio. |
| `esp-7` | 48px | Separación entre bloques grandes de una pantalla. |

Margen de página: 16px en móvil, 32px en escritorio. Ancho máximo de contenido sugerido: 1280px [Propuesta].

### 4.2 Escala de diapositiva (referencia) [Sistema]

`espacio-1` 16px · `espacio-2` 28px · `espacio-3` 56px (relleno de tarjeta) · `espacio-4` 72px (margen de diapositiva). Medidas en lienzo 1600×900.

---

## 5. Bordes y radios

| Token | App [Derivado] | Diapositiva [Sistema] | Uso |
|---|---|---|---|
| `radio-control` | 8px | 16px | Botones, campos, chips, sliders (pista). |
| `radio-tarjeta` | 14px | 36px | Tarjetas, paneles, modales, contenedor de tabla. |
| `radio-circulo` | 9999px | 9999px | Avatares, nodos, perilla del slider. |
| `trazo-borde` | 1px | 3px | Contorno de tarjetas y campos. |
| `trazo-filete` | 2px | 4px | Filete bajo encabezados, pestaña activa, conectores. |
| `foco` | 3px sólido `texto`, `offset 2px` | — | Anillo de foco de todo elemento interactivo. [Propuesta basada en el sistema] |

---

## 6. Sombras

| Token | Oscuro | Claro | Uso | Origen |
|---|---|---|---|---|
| `sombra-tarjeta` | `0 0 24px rgba(36, 107, 253, 0.18)` | `0 2px 8px rgba(20, 37, 62, 0.06)` | Tarjetas y paneles. Glow sutil en oscuro, nunca dominante. | [Sistema] |
| `sombra-elevada` | `0 0 32px rgba(36, 107, 253, 0.24)` | `0 8px 24px rgba(20, 37, 62, 0.12)` | Modales, menús desplegables, tooltips. | [Propuesta] |
| `brillo-avatar` | `0 0 28px rgba(0, 249, 253, 0.45)` | `0 4px 16px rgba(36, 107, 253, 0.18)` | Solo el anillo del avatar. | [Sistema] |

---

## 7. Componentes

### 7.1 Botones

| Variante | Fondo | Texto | Borde | Uso |
|---|---|---|---|---|
| **Primario** | `azul-electrico` | `sobre-acento` | ninguno | Una acción principal por pantalla. |
| **Secundario** | transparente | `texto` | 1.5px `azul-electrico` | Acciones alternativas. |
| **Texto / enlace** | transparente | `--conexion` (cian en oscuro, azul en claro) | ninguno | Acciones terciarias, “Ver detalle”. |
| **Etiqueta de acción** | `azul-electrico` | `sobre-acento`, estilo `etiqueta` | ninguno | Lema corto “EVIDENCIA → ACCIÓN”. No es clicable. |

Medidas [Derivado]: alto 40px (32px compacto, 48px grande) · relleno horizontal 20px · `radio-control` 8px · estilo `boton` (Inter 600, 15px) · ícono 16–18px a `esp-2` del texto.

Estados:

- **Hover:** primario con `filter: brightness(1.1)`; secundario y texto con fondo `resalte`. [Propuesta]
- **Activo / presionado:** `filter: brightness(0.92)`. [Propuesta]
- **Foco:** anillo `foco` (3px sólido `texto`, offset 2px). [Sistema]
- **Deshabilitado:** `opacity: 0.4`, `cursor: not-allowed`, sin hover. [Propuesta]
- Texto con mayúscula inicial (“Generar reporte”), no todo en mayúsculas.
- No hay botón destructivo en el sistema: `TODO: color de error`.

### 7.2 Tarjetas

- Fondo `superficie` · borde `trazo-borde` en `borde` (azul eléctrico en oscuro, azul hielo en claro) · `radio-tarjeta` · `sombra-tarjeta` · relleno `esp-5` (24px). [Sistema + Derivado]
- Encabezado opcional: título `h3` y filete inferior de `trazo-filete` en `filete`, con `esp-4` de separación. [Sistema]
- Cuerpo en `cuerpo`, color `texto-secundario` para descripciones.
- **Tarjeta KPI / Dato y fuente:** cifra en `display` (Poppins 700), unidad al lado en `h2` color `texto-secundario`, frase de lectura en `cuerpo`, y al pie `nota` con fuente y fecha separada por una línea `divisor`. Si el dato es simulado, chip “Dato simulado” (fondo `azul-hielo`, texto `texto`, `radio-control`). Una cifra protagonista por tarjeta.
- Layout de dos columnas: concepto a la izquierda, ejemplo o visual a la derecha.
- Prohibido: borde lateral de color, glow intenso, degradados.

### 7.3 Tablas [Propuesta con tokens del sistema]

- **Contenedor:** `superficie`, borde 1px `borde`, `radio-tarjeta`, `overflow: hidden`, `sombra-tarjeta`.
- **Encabezado:** fondo `azul-hielo` (en oscuro equivale a `superficie`, así que agrega una línea inferior de 2px en `filete`), texto `tabla-encabezado` en `texto-secundario`, mayúscula inicial, fijo (sticky) al hacer scroll.
- **Celdas:** estilo `tabla` (Inter 14px) en `texto`; relleno 12px vertical × 16px horizontal; alto mínimo de fila 44px (36px en modo compacto).
- **Divisores:** 1px `divisor` entre filas; sin líneas verticales.
- **Números:** alineados a la derecha, `tabular-nums`, unidades en el encabezado (“Ventas (M MXN)”), mismos decimales en toda la columna.
- **Texto:** alineado a la izquierda.
- **Hover de fila:** fondo `resalte`. **Fila seleccionada:** fondo `resalte` + casilla marcada (sin borde lateral de color).
- **Ordenar:** ícono de flecha 14px en `texto-secundario`; la columna activa en `--conexion`.
- **Pie de tabla:** fuente y fecha en `nota`, color `texto-secundario`.
- **Vacío:** mensaje en `cuerpo-sm` centrado, `texto-secundario`.

### 7.4 Sliders [Propuesta con tokens del sistema]

- **Pista:** alto 6px, `radio-circulo`, parte vacía en `pista`, parte llena en `azul-electrico`.
- **Perilla:** círculo de 20px, relleno `sobre-acento` (blanco), borde 2px `azul-electrico`, `sombra-tarjeta`. Hover: crece a 22px. Foco: anillo `foco`.
- **Etiqueta:** nombre arriba a la izquierda en `cuerpo-sm` color `texto-secundario`; valor actual arriba a la derecha en `tabla` peso 600, color `texto`, `tabular-nums`, con unidad (“12 %”, “$1.5 M”).
- **Mínimo y máximo:** bajo la pista en `nota`, `texto-secundario`.
- **Marcas de paso (opcional):** puntos de 4px en `texto-secundario`.
- **Deshabilitado:** `opacity: 0.4`.
- **Escenarios (pesimista / base / optimista):** usa slider con pasos marcados y nombres visibles en lugar de solo números.
- Área táctil mínima de 44×44px.

### 7.5 Campos de formulario (apoyo para la app) [Propuesta]

- Fondo `superficie` · borde 1px: en oscuro `pista`, en claro `#53677F` al 40 % de opacidad (el `borde` claro del sistema no alcanza contraste suficiente) · `radio-control` · alto 40px · texto `cuerpo`.
- Etiqueta arriba en `cuerpo-sm` peso 500, `texto-secundario`. Foco: borde `azul-electrico` + anillo `foco`.

### 7.6 Componentes del sistema (ya definidos) [Sistema]

- **Firma:** avatar circular de 132px (diapositiva) / 48px (app) con anillo `cian-logo` en oscuro y `azul-electrico` en claro, nombre en Comfortaa 500, filete y descriptor. Firmas: *Dra. Elda C. Morales · IA aplicada | marketing | negocios* y *Act. Cecilia Cancino · Financial & AI Capability Strategist* (avatar de Cecilia provisional).
- **Diagrama de nodos:** proceso de 4–6 pasos de izquierda a derecha; conectores `--conexion`; nodos en `superficie` con contorno; el paso clave relleno `azul-electrico`.
- **Portada 16:9:** panel con logo + filete, titular, subtítulo, etiqueta, red de nodos a la derecha y firma al pie.

---

## 8. Logo, íconos e imágenes

- **Logo:** `magia-logo-oscuro.png` sobre fondos oscuros y `magia-logo-claro.png` sobre claros (adaptación, pendiente de validar). Están en el sistema, grupo *Logos*. Nunca lo sustituyas por texto con fuente; deja aire alrededor. Vector oficial: pendiente.
- **Íconos:** lineales, minimalistas, trazo uniforme (1.5–2px), 16/20/24px, color `texto-secundario` o `--conexion`. El sistema no trae set de íconos: se sugiere **Lucide** [Propuesta]. Sin cerebros brillantes ni robots.
- **Imágenes:** fotografía o abstracciones de IA realistas, sin saturación, con espacio limpio para títulos.
- **Fondos decorativos:** redes de nodos, hexágonos y ondas de líneas finas solo en esquinas, nunca detrás de texto.

---

## 9. Variables CSS listas para usar

```css
/* magIA · tokens para app. Tema por defecto: oscuro */
:root, [data-theme="oscuro"] {
  --fondo: #081321;
  --superficie: #0C1B31;
  --azul-hielo: #0C1B31;
  --texto: #FFFFFF;
  --texto-secundario: #A8BBD0;
  --azul-electrico: #246BFD;
  --cian: #12CDE0;
  --cian-logo: #00F9FD;
  --sobre-acento: #FFFFFF;
  --borde: #246BFD;
  --filete: #246BFD;
  --conexion: var(--cian);
  --divisor: rgba(168, 187, 208, 0.16);   /* propuesta */
  --resalte: rgba(36, 107, 253, 0.12);    /* propuesta */
  --pista: rgba(168, 187, 208, 0.24);     /* propuesta */
  --sombra-tarjeta: 0 0 24px rgba(36, 107, 253, 0.18);
  --sombra-elevada: 0 0 32px rgba(36, 107, 253, 0.24); /* propuesta */
}

[data-theme="claro"] {
  --fondo: #F5F9FC;
  --superficie: #FFFFFF;
  --azul-hielo: #DBEAFE;
  --texto: #14253E;
  --texto-secundario: #53677F;
  --borde: #DBEAFE;
  --conexion: var(--azul-electrico);
  --divisor: #DBEAFE;   /* propuesta */
  --resalte: #DBEAFE;   /* propuesta */
  --pista: #DBEAFE;     /* propuesta */
  --sombra-tarjeta: 0 2px 8px rgba(20, 37, 62, 0.06);
  --sombra-elevada: 0 8px 24px rgba(20, 37, 62, 0.12); /* propuesta */
}

:root {
  /* Tipografía */
  --font-titulos: Poppins, "Aptos Display", system-ui, sans-serif;
  --font-texto: Inter, Lato, Aptos, system-ui, sans-serif;
  --font-firma: Comfortaa, Poppins, system-ui, sans-serif;

  /* Espaciado (derivado para app) */
  --esp-1: 4px;  --esp-2: 8px;  --esp-3: 12px; --esp-4: 16px;
  --esp-5: 24px; --esp-6: 32px; --esp-7: 48px;

  /* Radios y trazos (derivado para app) */
  --radio-control: 8px;
  --radio-tarjeta: 14px;
  --radio-circulo: 9999px;
  --trazo-borde: 1px;
  --trazo-filete: 2px;
}

:focus-visible { outline: 3px solid var(--texto); outline-offset: 2px; }
```

### Configuración de Tailwind (opcional)

```js
// tailwind.config.js · extend
colors: {
  fondo: 'var(--fondo)', superficie: 'var(--superficie)', hielo: 'var(--azul-hielo)',
  texto: 'var(--texto)', 'texto-2': 'var(--texto-secundario)',
  azul: 'var(--azul-electrico)', cian: 'var(--cian)', conexion: 'var(--conexion)',
  'sobre-acento': 'var(--sobre-acento)', borde: 'var(--borde)', divisor: 'var(--divisor)',
  resalte: 'var(--resalte)', pista: 'var(--pista)',
},
fontFamily: { titulos: ['Poppins', 'sans-serif'], texto: ['Inter', 'sans-serif'] },
borderRadius: { control: '8px', tarjeta: '14px' },
boxShadow: { tarjeta: 'var(--sombra-tarjeta)', elevada: 'var(--sombra-elevada)' },
```

---

## 10. Lista de control antes de entregar una pantalla

- [ ] Solo variables del sistema; ningún HEX suelto.
- [ ] Funciona en tema oscuro y en claro; el cian no aparece como texto en claro.
- [ ] Una acción primaria y una cifra protagonista por pantalla.
- [ ] Números con unidades, `tabular-nums`, fuente y fecha.
- [ ] Anillo de foco visible en todo elemento interactivo; áreas táctiles ≥44px.
- [ ] Ortografía y acentos revisados; “magIA” bien escrito.
- [ ] Ningún valor marcado como `TODO` inventado sin consultar.

## 11. Pendientes de homologación

Logo vectorial oficial · avatar ilustrado de Cecilia Cancino · QR de LinkedIn validados · colores de estado (éxito, advertencia, error, información) · set oficial de íconos · validar la versión clara del logo y el cian del logo (`#00F9FD`) frente al cian del kit (`#12CDE0`).
