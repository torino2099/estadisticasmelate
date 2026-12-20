# Lotometría Mexicana

Análisis estadístico de sorteos mexicanos: **Melate, Revancha, Revanchita y
Melate Retro**, con herramientas adicionales de **Fórmula Forzada, Rastro
Numérico y Chispazo** incluidas en la misma página.

© 2026 Eduardo Viveros (Link IA). Todos los derechos reservados — ver
[LICENSE](LICENSE). No es software libre: no copiar, redistribuir ni vender
sin autorización escrita.

## Qué incluye

- Pestañas por sorteo con último resultado, bolsa e histórico analizado.
- Clasificación de números (primos, compuestos, naturales).
- Calientes y fríos, combinaciones frecuentes (duetos, tríos, cuartetos).
- Histórico reciente con resalte de números.
- **Patrones y probabilidad** con guía de colores: ▲ caliente (naranja, sale
  más de lo esperado), ▼ frío (azul, sale menos), ● neutro (gris, cerca de
  lo esperado por azar) y zona típica (verde). Cada estado lleva icono y
  etiqueta, no solo color.
- Calculadora de probabilidad, boletos estrella, números al azar y panel
  Random de sorteo.
- Administrador para agregar resultados a mano o subir CSV/JSON
  (columnas `CONCURSO, R1–R7 o F1–F7, BOLSA, FECHA`).
- Tema claro/oscuro según el sistema, diseño responsive para móvil y
  escritorio.

## Cómo publicarla en GitHub

> **Importante, en simple:** todo lo que el navegador descarga se puede
> copiar. La versión `index.html` de este paquete va minificada y con aviso
> de copyright, lo que desanima la copia casual, pero **nadie puede impedir
> técnicamente que alguien guarde la página**. La protección real es legal
> (LICENSE) y de arquitectura — ver [SEGURIDAD.md](SEGURIDAD.md).

### Opción A — Repo privado (recomendado para guardar tu trabajo)

1. Crea un repositorio **privado** en GitHub.
2. Sube `index.html`, `config.example.js`, `README.md`, `LICENSE`, `SEGURIDAD.md`, `AUDITORIA.md` y `.gitignore`.
3. **No subas** la carpeta `privado-no-subir/` (fuente legible, tu `config.js` real y `diagnostico.html`): guárdala
   solo en tu computadora o en un respaldo privado. El `.gitignore` ya la
   excluye.
4. Ojo: si activas GitHub Pages desde un repo privado, la página publicada
   sigue siendo **pública** para quien tenga el enlace (salvo planes
   empresariales con control de acceso). Privado protege el repo, no la
   página servida.

### Opción B — Repo público + GitHub Pages (para compartirla)

1. Crea el repositorio público y sube los mismos archivos.
2. En *Settings → Pages*, publica desde la rama principal.
3. Acepta que cualquiera puede ver y guardar el código publicado
   (minificado). Tu respaldo legal es la LICENSE propietaria.

### Configuración opcional (Supabase)

Sin configurar nada, la página funciona en **modo local** con el histórico
incluido y guarda los sorteos que agregues solo en ese navegador.

Para sincronizar datos entre visitantes con Supabase, copia `config.example.js` como `config.js` y edítalo con
la URL de tu proyecto y **solo la clave pública (anon/publishable)**.
**Nunca** pongas la clave `service_role`. Protege las escrituras con
políticas RLS en Supabase: la clave pública por sí sola no debe permitir
modificar datos. `config.js` está en `.gitignore` para que no se suba por
accidente; si quieres que Pages use la nube, tendrás que subirlo a propósito
con la clave pública.

## Aviso

Herramienta de análisis histórico con fines informativos y de
entretenimiento. No está afiliada a Pronósticos para la Asistencia Pública.
Cada sorteo es independiente: ningún patrón aumenta la probabilidad de
ganar.

## Diagnóstico de conexión (privado)

`diagnostico.html` es una herramienta tuya para probar Supabase: precarga tu
configuración y puede probar acceso de administrador y permiso de guardado.
Por eso **no va en el paquete público**; úsala solo en tu computadora junto
a tu `config.js` real.
