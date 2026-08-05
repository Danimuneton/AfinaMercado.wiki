Módulo: Procesamiento de Órdenes (AfinaMercado)

Problema:
La creación de una orden mezclaba validación de disponibilidad del
instrumento, cálculo del total (incluyendo garantía opcional) y
notificación al comprador, todo dentro de la vista.

Solución arquitectónica:

- Service Layer: OrdenService orquesta el flujo completo de creación
  de la orden, sin conocer los detalles de validación ni de notificación.

- Builder (patrón creacional): OrdenBuilder construye la Orden paso a
  paso (Fluent Interface), validando disponibilidad de cada instrumento
  y datos obligatorios (comprador, líneas, dirección de envío) ANTES
  de permitir guardar en base de datos.

- Factory (patrón creacional): NotificadorFactory decide en tiempo de
  ejecución si se debe notificar por email real (PROD) o simplemente
  imprimir en consola (DEV), según la variable de entorno ENV_TYPE.
  El resto del código nunca sabe cuál implementación está usando.

Diagrama:

Vista (CrearOrdenView)
    -> OrdenService
        -> OrdenBuilder      (valida y arma los datos de la orden)
        -> NotificadorFactory (decide cómo notificar)

Beneficio:
La vista queda con menos de 15 líneas y sin lógica de negocio.
Toda regla de validación vive en el dominio (OrdenBuilder), y el
cambio de comportamiento de notificación (DEV/PROD) no requiere
tocar el Service ni la Vista.
