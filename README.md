# Salón Control — Dashboard Multi-Congregación

Propuesta visual e interactiva (**estilo Apple Liquid Glass · Modo Claro y Oscuro**) para que un salón compartido por varias congregaciones cristianas pueda gestionar de forma ordenada, autónoma y segura sus equipos únicamente durante los días y horarios asignados a cada congregación.

> **Demo interactivo en vivo:** https://somiltesesp.github.io/salon-control/

## Qué resuelve esta propuesta
- **Igualdad de privilegios entre congregaciones:** Cada congregación tiene su propio perfil con varios administradores encargados y el mismo nivel operativo durante su horario asignado (sin jerarquías entre congregaciones).
- **Bloqueo automático fuera de horario:** Si una congregación entra fuera de su turno, ve el panel en modo solo lectura con aviso de su próximo horario.
- **3 Columnas operativas en Desktop (computadora del salón):**
  1. **Aires Acondicionados:** 4 aires centrales del salón principal + 1 aire split independiente de la sala auxiliar *(respetando límites de temperatura del servidor)*.
  2. **Zoom:** Control de sesión en vivo, silenciar participantes, audio bidireccional (*Salón ↔ Zoom*), compartir pantalla TV y cámara de plataforma.
  3. **Audio, Micrófonos y Televisiones:** Selector rápido para **Música, Fotos y Videos**, volumen de bocinas (Salón y Sala Auxiliar) y 4 canales de micrófonos.
- **Apertura y Cierre desde el Teléfono (2 Puertas con Shutter):** Control seguro en versión móvil con pulsación mantenida (anti-toque accidental) y rutina **Cierre Seguro del Salón** que apaga A/C, TVs, audio, Zoom y baja ambos shutters.
- **Tranquilidad para el Administrador del Servidor:** Límites globales de temperatura (`20°C–25°C`), ventana de pre-enfriamiento, apagado automático de respaldo y bitácora de auditoría en vivo.

## Capturas de Referencia

| Vista Desktop · Modo Claro | Vista Desktop · Modo Oscuro | Vista Móvil · 2 Shutters |
| :---: | :---: | :---: |
| ![Desktop Claro](assets/01_mockup_desktop_claro.jpg) | ![Desktop Oscuro](assets/02_mockup_desktop_oscuro.jpg) | ![Móvil Shutters](assets/03_mockup_movil_shutters.jpg) |

## Visión Escalable
Esta arquitectura está planteada de forma modular para que pueda adaptarse fácilmente a **cualquier salón o congregación** (ajustando número de zonas de A/C, salas Zoom, pantallas, micrófonos y accesos shutter) conectándose vía API local o Home Assistant al servidor de climatización existente.
