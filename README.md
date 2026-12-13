# PET — Perdí el Ticket

**Lectura de patentes para estacionamientos, desde las cámaras que ya tenés.**

PET detecta los vehículos que ingresan por la barrera, lee la patente y guarda
el registro con hora exacta y foto del vehículo. Corre en una sola PC del
sitio: sin nube, sin hardware adicional y sin depender de internet.

[![Video demo: ingreso real en un sitio en producción, patentes difuminadas por privacidad](activos/poster-video.jpg)](activos/pet-demo.mp4)

▶ **[Ver el video demo (53 segundos)](activos/pet-demo.mp4)** — ingresos reales
de día y de noche grabados en un sitio en producción. Las patentes están
difuminadas por privacidad; los datos del panel son de demostración.

## Cómo funciona

```mermaid
flowchart LR
    A[Cámara RTSP existente<br/>Dahua / Hikvision] --> B[PET detecta el ingreso<br/>zona de ingreso configurable]
    B --> C[Ráfaga de cuadros<br/>OCR de la patente]
    C --> D[Votación entre lecturas<br/>sin acuerdo: «?» en rojo]
    D --> E[Registro guardado<br/>hora exacta + foto obligatoria]
```

1. **Solo ingresos.** Cada cámara tiene su zona de ingreso configurable: PET
   registra los vehículos que entran por la barrera, no el movimiento general
   del playón.
2. **Votación, no una sola lectura.** Cada pasada junta múltiples lecturas de
   la patente y decide por votación. Si las lecturas no coinciden en una
   posición, el panel lo marca con «?» en rojo en vez de inventar un carácter.
3. **Foto obligatoria.** Cada registro guarda la mejor foto del vehículo. Si
   la foto no se guarda, el registro no se guarda: siempre hay evidencia
   visual de cada ingreso.
4. **Motos incluidas.** Se detectan por formato de patente y se registran
   como tipo «moto».

## El panel

Consulta de ingresos con foto y hora exacta (datos de demostración):

![Panel de consulta de PET](activos/captura-consulta.jpg)

Búsqueda por patente para saber por dónde ingresó un vehículo y a qué hora:

![Búsqueda por patente en PET](activos/captura-busqueda.jpg)

Últimos registros con su nivel de seguridad de lectura:

![Últimos registros en PET](activos/captura-ultimos-registros.jpg)

## Números medidos

Cifras de bancos de prueba con video y recortes reales, no estimaciones:

| Medición | Resultado |
|---|---|
| Banco de 7 videos reales de ingreso | 9 de 11 patentes exactas; el resto parciales con «?» marcado, sin inventar caracteres |
| Registros fantasma en ese banco | 0 en 286 cuadros analizados (detector con zona de ingreso) |
| OCR por recorte individual (171 recortes reales) | 71,9 % exactos; la votación entre las lecturas de la pasada decide el registro final |
| Cierre de pasada | Se decide al juntar 5 lecturas exactas idénticas |

## Requisitos

- Cámaras **Dahua o Hikvision** con RTSP ya instaladas, apuntando al ingreso.
- Una **PC Windows** en el sitio, en la misma red que las cámaras.
- Sin nube y sin internet: todo el procesamiento y los datos quedan en el
  sitio.

## Privacidad y seguridad

- Los registros y fotos se **borran automáticamente a las 48 horas**; el
  archivo semanal (solo CSV, sin fotos) se acota a 2 semanas.
- Las credenciales de las cámaras se guardan **cifradas en la propia PC**
  (DPAPI de Windows) y nunca viajan a la nube.
- El panel es local: los datos de ingresos no salen del sitio.

## Instalación y puesta a punto

La instalación incluye relevamiento de cámaras, configuración de la zona de
ingreso por cámara, ajuste de lectura sobre el ingreso real y capacitación de
uso del panel. PET queda corriendo en segundo plano, sin consola, con arranque
simple para el personal del sitio.

## Preguntas frecuentes

**¿Lee motos?** Sí: las detecta por formato de patente y las registra como
tipo «moto».

**¿Funciona de noche?** Sí: el video demo incluye ingresos nocturnos con la
misma cámara.

**¿Qué pasa si una patente no se lee completa?** El registro se guarda igual
con «?» en las posiciones sin acuerdo y la foto del vehículo como evidencia.
Nunca se inventa un carácter.

**¿Necesita internet?** No. PET es un sistema local: una PC, tus cámaras, tus
datos.

**¿Hay que cambiar las cámaras?** No, si ya tenés Dahua o Hikvision con RTSP
apuntando al ingreso.

## Estado

En producción en un estacionamiento real, registrando ingresos todos los días.
Versión actual: **v1.10.8**.

Stack: Python · FastAPI · OpenCV · OCR de patentes · SQLite

## Cómo se consigue

PET es un producto comercial: el código no es público y se entrega con la
compra e instalación. También ofrezco instalación y puesta a punto en sitios
con cámaras Dahua o Hikvision ya instaladas.

**Pedí una demo en tu sitio:** atenciafab@gmail.com

## Licencia

Propietaria. Todos los derechos reservados.
