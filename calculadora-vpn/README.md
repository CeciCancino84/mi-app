# Calculadora de iniciativas: VPN, TIR y payback

Herramienta para presentar iniciativas a la dirección. Responde tres preguntas en una sola pantalla:

1. **¿Crea valor?** → VPN (valor presente neto).
2. **¿Rinde más de lo que exigimos?** → TIR (tasa interna de retorno) contra la tasa de descuento.
3. **¿En cuánto tiempo recuperamos el dinero?** → Payback simple (y descontado como referencia).

Además muestra qué pasa si los flujos salen **20 % peor o 20 % mejor**, y un **semáforo** con la recomendación.

## Cómo se usa (sin instalar nada)

1. Abre `index.html` con doble clic. Funciona en Chrome, Edge, Safari o Firefox.
2. Cambia los datos de la izquierda: nombre, inversión inicial, tasa de descuento, horizonte y flujos de cada año. Todo se recalcula al instante.
3. "Restablecer valores" regresa a los valores iniciales. "Imprimir" permite guardar la página como PDF para la junta.
4. "Tema claro / Tema oscuro" cambia la apariencia (el oscuro es el de la marca magIA).
5. **"Copiar para mi consultor"** arma un texto con la instrucción del consultor estratégico, los supuestos actuales, los resultados, la sensibilidad y el semáforo, y lo copia al portapapeles. Aparece el aviso "Copiado, pégalo en Claude". Solo tienes que pegarlo en una conversación nueva de Claude.

### Cambiar la instrucción del consultor

En `index.html`, busca `INSTRUCCION_CONSULTOR` y reemplaza el texto entre las comillas invertidas. La instrucción actual pide 3 hallazgos, 2 riesgos y 3 preguntas para dirección, en máximo 200 palabras, y cierra con "Validar con las cifras de la app".

Con internet se cargan las fuentes Poppins e Inter. Sin internet funciona igual, con fuentes del sistema.

## Panel "Consultor estratégico" (API de Claude)

El panel manda a Claude la instrucción del consultor más los supuestos y resultados que hay en pantalla, y muestra su respuesta ahí mismo.

1. Consigue una clave de API en la consola de Anthropic (console.anthropic.com → API Keys).
2. Pégala en el campo "Clave de API de Anthropic". Se ve como puntitos.
3. Presiona **"Pedir análisis"**. Tarda entre 10 y 60 segundos.

Si algo falla, el panel dice por qué en lenguaje sencillo: clave inválida, sin saldo, modelo inexistente, límite de solicitudes, servicio saturado, sin conexión o tiempo agotado.

**Modelo:** está en la constante `MODELO_CLAUDE`, al inicio de `index.html` (hoy `claude-opus-5-5`). Para usar otro, cambia solo ese texto; por ejemplo, `claude-sonnet-5-5` es más económico. La llamada pide esfuerzo bajo (`effort: "low"`) porque la respuesta es corta. Si el modelo rechaza la solicitud por sus filtros de seguridad, la API la reintenta sola con otro modelo (`fallbacks: "default"`).

La sección [Seguridad](#seguridad) explica cómo se maneja la clave. Léela antes de usar el panel.

## Seguridad

**La clave de API nunca se guarda en archivos.** Se pega cada vez que abres la app, vive solo mientras la pestaña está abierta y desaparece al cerrarla.

### Cómo se maneja la clave

- **Dónde vive:** solo en la memoria de la pestaña (`sessionStorage`). Al cerrar la pestaña desaparece. El botón "Borrar" la quita al momento.
- **Dónde NO vive:** no se guarda en ningún archivo, ni en el código, ni en este README, ni en `localStorage`. Si compartes `index.html`, la clave no viaja con él.
- **A dónde se envía:** solo a `api.anthropic.com`. La página tiene una regla de seguridad (Content-Security-Policy) que le impide conectarse a cualquier otro sitio, y la respuesta se muestra como texto plano, sin ejecutar nada.
- **El riesgo que sí existe:** para que el navegador pueda llamar a la API directamente se usa el encabezado `anthropic-dangerous-direct-browser-access: true`. "Dangerous" (peligroso) porque la clave queda expuesta en el navegador: cualquiera con acceso a esa computadora y a las herramientas de desarrollador podría verla mientras la pestaña está abierta.
- **Por eso:** úsalo **solo con datos ficticios y para uso personal**. No en una computadora compartida, no con cifras reales de la empresa y no lo publiques como sitio web para otras personas. Para eso se necesita un pequeño servidor que guarde la clave del lado del servidor.
- **Buena práctica:** crea una clave exclusiva para esta app, ponle un límite de gasto bajo en la consola de Anthropic y revócala cuando termines la sesión o la clase.

### Qué protege el `.gitignore`

Si subes esta carpeta a GitHub u otro repositorio, el archivo `.gitignore` evita que se suban por accidente:

| Qué excluye | Ejemplos | Por qué |
|---|---|---|
| Variables de entorno | `.env`, `.env.local` | Es donde suelen guardarse claves de API. |
| Claves y certificados | `*.key`, `*.pem`, `*.p12`, `*.pfx`, `*.crt` | Son credenciales. |
| Carpetas de datos reales | `datos-reales/`, `datos/`, `data/`, `real/`, `confidencial/`, `privado/` | La app solo debe usarse con datos ficticios. |
| Hojas exportadas | `*.xlsx`, `*.xls`, `*.csv` | Pueden traer cifras reales de la empresa. |

Supuestos que tomé al armarlo:
- **Carpeta de datos reales:** no tiene un nombre definido, así que cubrí los nombres más comunes. Si usas otro, agrégalo al `.gitignore` con `/` al final (por ejemplo, `finanzas-2026/`).
- **Excel y CSV:** los excluí todos por precaución. Si algún día quieres versionar un archivo de ejemplo con datos ficticios, agrega una línea como `!ejemplo-ficticio.csv`.
- Se permite un `.env.example` (sin valores reales) por si más adelante se documentan variables.

**Importante:** el `.gitignore` solo evita subidas *nuevas*. Si una clave ya se subió alguna vez a un repositorio, revócala en la consola de Anthropic y crea otra; borrarla del archivo no basta.

## Valores iniciales

Iniciativa ficticia: **Automatizar reportes con IA** (por eso aparece el chip "Dato simulado").

| Concepto | Valor |
|---|---|
| Inversión inicial (año 0) | $600,000 MXN |
| Tasa de descuento | 12 % anual |
| Horizonte | 5 años |
| Flujos años 1 a 5 | $150,000 · $280,000 · $320,000 · $320,000 · $320,000 |

Resultados con estos valores:

| Indicador | Resultado |
|---|---|
| VPN | $369,855 MXN |
| TIR | 31.9 % |
| Payback simple | 2.53 años (descontado: 3.07 años) |
| VPN con flujos −20 % | $175,884 MXN |
| VPN con flujos +20 % | $563,826 MXN |
| Semáforo | **Verde** |

Para cambiar los valores con que abre la página, edita el bloque `INICIAL` al inicio del `<script>` en `index.html`. Para una iniciativa real, cambia `DATOS_SIMULADOS` a `false` y desaparece el chip.

## Reglas del semáforo

Se evalúan en este orden:

| Color | Regla |
|---|---|
| Rojo · No crea valor | El VPN base es negativo. |
| Verde · Adelante | El VPN base es positivo, la TIR supera la tasa de descuento **y** el VPN sigue en cero o más con flujos −20 %. |
| Amarillo · Con cautela | Cualquier otro caso: el VPN es positivo pero con −20 % se vuelve negativo, o la TIR no supera la tasa, o el VPN es exactamente cero. |

**Supuestos que tomé** (revísalos):

- Tu regla de verde y la de amarillo se traslapan (un proyecto puede tener VPN positivo, TIR mayor a la tasa y aun así volverse negativo con −20 %). Le di prioridad al amarillo: verde solo si además resiste el −20 %.
- Los casos que tus reglas no cubrían (VPN exactamente cero, o VPN positivo con TIR que no existe o no supera la tasa) los mandé a amarillo.
- La sensibilidad mueve solo los flujos anuales; la inversión inicial no cambia.
- Los flujos ocurren al final de cada año y la tasa es anual y constante.

## Cómo verifico los cálculos

La página tiene esta misma sección al final, con tus números ya sustituidos. En resumen:

**1. VPN.** Cada flujo se trae a pesos de hoy dividiéndolo entre (1 + tasa) elevado al año, se suman y se resta la inversión.

`VPN = −Inversión + F1/(1+t)^1 + F2/(1+t)^2 + … + Fn/(1+t)^n`

En Excel en español, con los flujos de los años 1 a 5 en B1:B5: `=VNA(12%; B1:B5) - 600000` → 369,855.
Cuidado: `VNA` empieza a descontar desde el año 1; la inversión del año 0 se resta aparte y sin descontar.

**2. TIR.** Es la tasa que deja el VPN en cero. En Excel: `=TIR(A1:A6)` con −600,000 en A1 y los cinco flujos debajo → 31.9 %. Prueba: si usas 31.9 % como tasa en el paso 1, el VPN da cero.

**3. Payback.** Suma los flujos año por año hasta que el acumulado pase de negativo a positivo. Al cierre del año 2 faltan 170,000; el año 3 aporta 320,000. Payback = 2 + 170,000 ÷ 320,000 = **2.53 años**.

**4. Sensibilidad.** Multiplica cada flujo por 0.8 (o 1.2), deja la inversión igual y repite el paso 1: −20 % → 175,884; +20 % → 563,826.

La tabla "Detalle año por año" de la página muestra el factor de descuento, el flujo descontado y los acumulados, para que puedas copiarla a Excel y cuadrar renglón por renglón.

Los cálculos se validaron contra un cálculo independiente (Python): mismos VPN, TIR y escenarios al peso.

## Pendientes del sistema de diseño (DESIGN.md)

- **Colores del semáforo: provisionales.** DESIGN.md no define colores de estado, así que están como variables `--estado-verde`, `--estado-amarillo` y `--estado-rojo` marcadas `TODO` al inicio del `<style>`. Para cambiarlos, reemplaza esos tres valores (uno para tema oscuro y otro para claro). El estado siempre va acompañado de ícono y palabra, no solo de color.
- **Logo:** no se incluyó porque los archivos `magia-logo-oscuro.png` / `magia-logo-claro.png` no están en esta carpeta y el sistema prohíbe sustituirlo por texto.
- Íconos lineales estilo Lucide, dibujados dentro del archivo (sin descargas).

## Archivos

- `index.html`: la calculadora completa, en un solo archivo (incluye el panel del consultor).
- `README.md`: este documento.
- `.gitignore`: evita que se suban claves, certificados o datos reales a un repositorio (ver [Seguridad](#seguridad)).
