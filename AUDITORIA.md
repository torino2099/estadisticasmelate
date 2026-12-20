# Auditoría — Lotometría Mexicana, proyecto completo (2026-12-19)

Proyecto revisado: `estadisticasmelate-main.zip` con `index.html`
(1,165,861 bytes, idéntico al ya auditado en la ronda anterior),
`config.js` y `diagnostico.html`. Se reaplicaron las correcciones de la
ronda anterior y se revisaron los dos archivos nuevos.

## config.js — clave publishable, no secreta

- La clave guardada es **publishable** (`sb_publishable_…`), pública por
  diseño y pensada para el navegador. **No** es `service_role` ni
  `sb_secret`: no hay secreto que rotar.
- Aun así, el paquete público trae solo `config.example.js` sin valores;
  tu `config.js` real queda fuera del zip y en `.gitignore`.
- Condición de seguridad: la clave publishable solo es segura si en
  Supabase la tabla `draws` tiene **RLS activado** (lectura pública,
  escritura solo para tu correo). Verifica eso antes de publicar la
  conexión; sin RLS, cualquiera con la clave podría escribir.

## diagnostico.html — fuera del paquete público

Es una herramienta privada de mantenimiento: precarga tu URL y clave,
revela la estructura de la tabla `draws` y permite probar acceso de
administrador y permiso de guardado (crea y borra un sorteo de prueba).
Publicarla daría a cualquiera un mapa de tu backend y una pantalla de
login lista para probar contraseñas. Decisión: **excluida del paquete**,
queda en tu carpeta privada junto a tu `config.js`.

Correcciones aplicadas a tu copia privada de diagnóstico:

- Campo de clave como `password` (antes se veía en texto plano al
  precargarse).
- `noindex, nofollow` y política CSP que solo permite conectar a
  `*.supabase.co`.
- Aviso de copyright y de no publicar.
- Ya traía buenas defensas: detecta y rechaza claves `sb_secret` y
  `service_role`, enmascara la clave en el reporte y escapa el texto
  antes de insertarlo en HTML. Sin XSS explotable encontrado.

## index.html — correcciones reaplicadas

Sin errores de sintaxis. Corregidos: `config.js` referenciado y ausente,
fechas inválidas (31 de febrero), filas de `localStorage`/Supabase sin
validar, subida de archivos sin límite (ahora 5 MB, solo .csv/.json),
login de Rastro Numérico sin límite de intentos (bloqueo 30 s tras 5
fallos), canvas sin contexto, gráficos en blanco sin aviso si el CDN no
carga, foco del modal y anuncio del mapa de calor para lectores de
pantalla. CSP, copyright en código y pie, LICENSE propietaria y versión
de publicación minificada. Detalle completo en la auditoría de la ronda
anterior.

## Patrones y probabilidad — contraste reforzado

Paleta saturada y diferenciada, notoria en tema claro y oscuro:

- ▲ **Caliente**: naranja-rojo intenso · ▼ **Frío**: azul eléctrico ·
  ● **Neutro**: gris azulado · **Zona típica**: verde vivo ·
  **Desértico**: magenta.
- Guía de colores como pastillas rellenas de color sólido con icono y
  etiqueta; texto sobre color con contraste AA (≥4.5:1).
- Mapa por decenas: celdas con relleno fuerte (neutro también relleno),
  borde grueso, número en negrita e icono ▲▼● visible.
- Barras por decena coloreadas según estado (caliente/frío/normal/
  desértico) y pastillas de estado rellenas.
- Gráficos: histórico naranja vs. teórico azul con bordes marcados;
  suma en verde vivo (zona típica) vs. gris, curva normal roja gruesa.
- Tarjetas de la sección con borde marcado y título en degradado
  azul → verde → naranja. Nunca se depende solo del color: iconos y
  etiquetas en todo.

## Qué se probó y qué no

- ✅ Sintaxis JS de todos los bloques (legible, minificada y diagnóstico)
  con `node --check`.
- ✅ Carga y operación en DOM local (jsdom), legible y minificada: 4
  pestañas, sección Patrones y probabilidad con guía, 60 celdas del mapa,
  pastillas y barras por decena, cambio de pestaña y calculadora, sin
  errores. Diagnóstico carga con campo de clave protegido.
- ✅ Paquete sin la clave real ni la URL del proyecto (verificado por
  búsqueda en los archivos del zip).
- ⚠️ No probado: navegador gráfico real (Chart.js con CDN en vivo),
  conexión real a Supabase (requiere tu proyecto y verificar RLS) ni el
  histórico embebido contra la fuente oficial de Pronósticos.
