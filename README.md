# PET — Perdí el Ticket

**Lectura de patentes para estacionamientos, desde las cámaras que ya tenés.**

PET detecta los vehículos que ingresan por la barrera, lee la patente y guarda
el registro con hora exacta y foto del vehículo. Corre en una sola PC del
sitio: sin nube, sin hardware adicional y sin depender de internet.

<video controls preload="metadata" poster="activos/poster-video.jpg" src="https://raw.githubusercontent.com/enrrutador/PET/main/activos/pet-demo.mp4" width="100%"></video>

[![Video demo: ingreso real en un sitio en producción, patentes difuminadas por privacidad](activos/poster-video.jpg)](https://github.com/enrrutador/PET/raw/main/activos/pet-demo.mp4)

▶ **[Ver el video demo (35 segundos)](https://github.com/enrrutador/PET/raw/main/activos/pet-demo.mp4)** — ingresos reales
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

## Ajustado en un estacionamiento real

PET no se desarrolló en un laboratorio: fue ajustado y entrenado en un
estacionamiento real en producción, registrando ingresos todos los días, para
obtener mayor eficiencia en las condiciones que de verdad aparecen en un
ingreso: luz cambiante a lo largo del día, noche con las luces del vehículo
encendidas, lluvia y patentes sucias o gastadas.

Por eso cada instalación es a medida: la zona de ingreso y la lectura se
calibran sobre tu barrera, tus cámaras y tus vehículos, no sobre valores de
fábrica. Ese trabajo en sitio es justamente para que las lecturas inciertas
sean la excepción y no la norma. Y si aun así una pasada no cierra, el
sistema no adivina: la votación entre lecturas decide el registro, y donde no
hay acuerdo el panel marca «?» en rojo con la foto del vehículo como
evidencia. Es un respaldo honesto, no el funcionamiento esperado.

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

## Instalación a medida

PET no es un programa genérico que se instala y listo. Cada estacionamiento
tiene su barrera, su luz, sus cámaras y su flujo de vehículos, y la
instalación se adapta a eso:

1. **Relevamiento del ingreso:** cámaras existentes, ángulos, iluminación de
   día y de noche, y por dónde entran realmente los vehículos.
2. **Calibración en sitio:** zona de ingreso y lectura ajustadas sobre tu
   barrera y tus cámaras, con vehículos reales de tu sitio, hasta que el
   registro salga limpio en las condiciones de todos los días.
3. **Capacitación del personal:** uso del panel, búsqueda por patente y qué
   hacer ante un registro marcado.
4. **Puesta a punto posterior:** revisión con los primeros días de registros
   reales y reajuste fino si el sitio lo pide.

PET queda corriendo en segundo plano, sin consola, con arranque simple para
el personal del sitio. La instalación a medida es parte del producto: es lo
que hace que el sistema rinda en tu ingreso y no solo en el nuestro.

## Adaptable a tu operación

Y no solo se calibra la instalación: el software también se adapta a la
necesidad y la utilidad de cada cliente. Cada estacionamiento trabaja
distinto, así que dentro de la instalación se ajusta a pedido, por ejemplo:

- **Qué se registra y qué no:** solo ingresos por la barrera, o también
  otros movimientos que a tu operación le sirva tener registrados.
- **Tiempos de retención:** cuánto tiempo se guardan registros y fotos antes
  del borrado automático, según tu necesidad de consulta y tu política de
  datos.
- **Exportación a tu manera:** el formato y los datos que necesites para
  cruzar los ingresos con tu administración o tu sistema de tickets.
- **Alertas y flujo de trabajo:** avisos ante ingresos marcados o situaciones
  que tu personal tenga que revisar, integrados a cómo ya trabajan en el
  sitio.
- **Pantallas y permisos según el personal:** qué ve y qué puede hacer cada
  rol, para que el panel sea simple para quien lo usa todos los días.

La idea es simple: PET se adapta a tu operación, no al revés. Lo que tu
sitio necesite y el sistema base no traiga, se evalúa y se adapta como parte
de la instalación.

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

PET es un producto comercial, con dos formas de conseguirlo:

- **Compra del producto**, con instalación a medida y adaptación del
  software a tu operación incluidas: el código no es público y se entrega
  con la compra.
- **Contratación de la instalación y puesta a punto** en tu sitio, si ya
  tenés cámaras Dahua o Hikvision instaladas y querés el sistema calibrado
  y adaptado sobre tu ingreso.

**Pedí una demo en tu sitio:** atenciafab@gmail.com

## Licencia

Propietaria. Todos los derechos reservados.

<sub>Componentes de código abierto: fast-plate-ocr y open-image-models (MIT, © ankandrew).</sub>
