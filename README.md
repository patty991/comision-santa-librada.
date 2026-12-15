# Comisión vecinal Santa Librada

Sitio liviano para los vecinos del barrio Santa Librada (Asunción) durante la emergencia.
Una sola página de texto, sin imágenes ni archivos externos, que se guarda en el celular para abrir sin internet.

## Cómo actualizarlo

Todo está en `index.html`:

- **Cifras de luz**: buscá `casas sin luz` y cambiá los números y la fecha del relevamiento.
- **Avisos**: en el script, al final, la lista `AV`. Cada aviso es `["fecha","título","texto"]`. El más nuevo va primero.
- Si cambiás algo, subí también el número en `sw.js` (`const C='v1'` → `'v2'`) para que los celulares tomen la versión nueva.

No publicar nombres, números de casa ni datos personales de vecinos.
