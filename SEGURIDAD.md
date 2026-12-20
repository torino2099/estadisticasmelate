# Seguridad y anti-copia — Lotometría Mexicana

## La verdad en simple

Todo lo que corre en el navegador del visitante **se puede copiar**: la
página, los datos incluidos y los algoritmos. Minificar y poner avisos de
copyright desanima la copia casual y deja clara tu autoría, pero no lo
impide técnicamente. Tampoco sirve bloquear el clic derecho o la selección
de texto: es cosmético, se salta en segundos y empeora la experiencia de tus
usuarios legítimos. Por eso no se aplicó.

La protección real se construye por niveles:

## Nivel 1 — Repo privado + no publicar la fuente (ya aplicado)

- Repositorio **privado** en GitHub para guardar tu trabajo.
- Se publica solo la versión minificada (`index.html`); la fuente legible
  queda fuera del repo, en tu poder.
- LICENSE propietaria (todos los derechos reservados) y avisos de copyright
  en código y pie de página: tu respaldo legal si alguien la copia o la
  vende.
- Sin secretos en el código: la clave de Supabase de tu `config.js` es
  **publishable** (pública por diseño, pensada para el navegador); no es la
  `service_role` ni una `sb_secret`, así que no hay que rotarla. Aun así el
  paquete trae solo `config.example.js` sin valores y tu `config.js` real
  queda fuera, en `.gitignore`. Antes de publicar la conexión, verifica en
  Supabase que la tabla `draws` tenga **RLS activado** con lectura pública y
  escritura solo para tu correo: la clave publishable es segura solo con
  esas políticas.
- `diagnostico.html` queda **fuera del paquete público**: precarga tu
  configuración, revela la estructura de la tabla y permite probar login y
  guardado; es herramienta privada de mantenimiento.
- **Ojo con GitHub Pages:** aunque el repo sea privado, la página que Pages
  sirve queda **pública** para quien tenga el enlace, salvo planes
  empresariales (GitHub Enterprise) con control de acceso a Pages. Repo
  privado protege el código guardado, no la página publicada.

Este nivel protege contra la copia casual y te da base legal, pero quien
abra la página puede guardarla completa, con datos y algoritmos.

## Nivel 2 — Recomendado: frontend mínimo + backend propio

La única forma de que tus datos y algoritmos **no** lleguen completos al
navegador es que no vivan ahí:

- **Frontend mínimo:** la página solo pinta resultados; no incluye el
  histórico completo ni las fórmulas de patrones/probabilidad.
- **Backend propio** (Cloudflare Workers/Pages Functions o Vercel
  Functions): ahí corren los cálculos de patrones, probabilidad y boletos,
  y ahí vive el histórico (base de datos o archivos privados).
- La página pide al backend solo el resultado ya calculado (por ejemplo,
  "calientes de Melate" o "probabilidad de esta combinación"), nunca la
  base completa ni el código que la procesa.
- Así, aunque alguien copie el frontend, se lleva una cáscara vacía: sin
  datos ni algoritmos no puede clonar el servicio.

Costo típico: estos servicios tienen planes gratuitos suficientes para
empezar; pagas solo si el tráfico crece.

## Nivel 3 — Acceso restringido y licencias (si la vendes)

- **Login obligatorio** antes de usar la herramienta:
  - **Cloudflare Access** (si el backend vive en Cloudflare): puerta de
    acceso por correo/código, sin programar el login.
  - **Supabase Auth** (ya tienes proyectos Supabase): cuentas de usuario,
    con políticas RLS para que cada quien vea solo lo suyo.
- **Licencias por usuario:** cada cliente con su cuenta; si deja de pagar,
  se desactiva su acceso en el servidor. La licencia se hace cumplir en el
  backend, no en el navegador (ahí siempre se puede saltar).
- Registro de uso por cuenta para detectar cuentas compartidas o abuso.

## Qué NO protege (aunque se venda como "anti-copia")

- Bloquear clic derecho, selección de texto o teclas F12.
- Ofuscación fuerte del JavaScript: retrasa la lectura, no la impide, y
  puede romper la página o espantar antivirus/navegadores.
- "Contraseñas" verificadas solo en el navegador (como el acceso de
  administrador local actual): sirven para evitar cambios accidentales, no
  como seguridad real. La seguridad real de escritura es Supabase con RLS
  o tu backend con login.

## Ruta sugerida

1. Hoy: repo privado + versión minificada + LICENSE (este paquete).
2. Cuando quieras venderla o compartirla sin regalar el motor: mover datos
   y algoritmos a un backend (Nivel 2).
3. Al vender: login + licencias por usuario (Nivel 3).
