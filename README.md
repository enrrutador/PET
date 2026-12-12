# PET — Perdí el Ticket

Sistema local de lectura de patentes para estacionamientos. Detecta vehículos que
ingresan por la barrera, lee la patente con OCR y guarda el registro con hora
exacta y foto del vehículo.

## Qué hace

- Lee patentes argentinas desde cámaras RTSP Dahua/Hikvision existentes, sin
  hardware adicional.
- Votación entre múltiples lecturas por pasada: si las lecturas no coinciden en
  una posición, lo marca en rojo en el panel en vez de inventar un carácter.
- Foto obligatoria en cada registro: si la foto no se guarda, el registro no
  se guarda.
- Solo registra vehículos que ingresan por la barrera (zona de ingreso
  configurable por cámara).
- Detecta motos por formato de patente y las registra como tipo «moto».
- Borrado automático a las 48 horas; archivo semanal acotado a 2 semanas.
- Credenciales de cámaras cifradas en la propia PC; nunca viajan a la nube.
- Corre en una sola PC Windows, en segundo plano, sin consola.

## Stack

Python · FastAPI · OpenCV · OCR de patentes (modelo cct-xs) · SQLite

## Estado

En producción en un estacionamiento real, registrando ingresos todos los días.
Versión actual: v1.10.x.

## Cómo se consigue

PET es un producto comercial. El código no es público: se entrega con la compra
e instalación, o se puede ver funcionando en una demo en vivo.

También ofrezco instalación y puesta a punto en sitios con cámaras Dahua o
Hikvision ya instaladas.

Contacto: atenciafab@gmail.com

## Licencia

Propietaria. Todos los derechos reservados.
