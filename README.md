# Doctor de Cultivos

Juego web (PWA, funciona sin conexión) para aprender qué producto usar y cuándo contra Botrytis, oidio, mildeo velloso, ácaros, thrips y minador/mosca blanca/áfidos.

Basado en la lista de referencia *Fungicidas, acaricidas e insecticidas usados en la floricultura* de CEM Seeds.

**Aviso:** material educativo. No sustituye la etiqueta del producto ni a un técnico. Las dosis se transcribieron de una foto de la lista: verifícalas antes de usarlas.

## Modos
Diagnóstico · Receta · Datos · Rotación · Mixto · Libro de consulta

## Uso en Android
Abre la página en Chrome → menú ⋮ → **Instalar app** / **Añadir a pantalla de inicio**.

## Desarrollo
Es un solo `index.html` sin dependencias. Los datos están al inicio del script (`SECS`).

## v2
- Rotación con semáforo de riesgo y códigos FRAC/IRAC (verifica en frac.info e irac-online.org).
- Árbol de diagnóstico (Marschner, tabla 12.1), detective de nutrientes, enemigos naturales, hortalizas.
- Galería de referencias: para añadir una imagen edita `GAL` en index.html (campos img, auth, lic, url). Solo licencia abierta con autor y enlace.
