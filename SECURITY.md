# Política de Seguridad — Salón Control

## Alcance
Este repositorio contiene una propuesta estática pública (`index.html` y `assets/`) publicada mediante GitHub Pages. No almacena credenciales, llaves privadas ni bases de datos de producción.

## Controles Implementados
- **Content-Security-Policy (CSP):** Restringe orígenes de scripts, estilos, imágenes, objetos (`object-src 'none'`), etiquetas base (`base-uri 'self'`) y formularios (`form-action 'self'`).
- **Referrer Policy:** `<meta name="referrer" content="strict-origin-when-cross-origin" />` para minimizar fuga de contexto en enlaces externos.
- **Integridad CI:** GitHub Actions valida en cada push y pull request la ausencia de secretos/archivos sensibles, la presencia de las etiquetas de seguridad y la existencia de todas las rutas locales referenciadas.

## Reporte de Vulnerabilidades
Si detectas un problema de seguridad o configuración en este repositorio, por favor abre un aviso privado a través de **GitHub Security Advisories** en el repositorio `SomiltesEsp/salon-control` o contacta directamente a los mantenedores de **SomiltesEsp**. No publiques detalles explotables en issues públicos antes de coordinar la remediación.
