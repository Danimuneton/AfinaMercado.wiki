# Implementación del Patrón Creacional — Módulo de Órdenes

## El problema

Antes de este refactor, crear una orden significaba meter en la vista de
Django todo junto: revisar si el instrumento seguía disponible, calcular
el total, sumar la garantía si aplicaba, y avisarle al comprador. Todo
mezclado, difícil de testear y difícil de cambiar sin romper algo.

## La solución

Dividimos el flujo en tres piezas con responsabilidades separadas:

**OrdenService** — es el que recibe la orden desde la vista y decide el
orden de los pasos: primero construye la orden, después notifica. No
valida nada él mismo, solo coordina.

**OrdenBuilder** (patrón Builder) — vive en domain/orden_builder.py.
Arma la orden pieza por pieza (comprador, líneas, garantía, envío) y
solo cuando se llama a .build() revisa que todo esté completo y válido.
Si un instrumento ya fue vendido o falta algún dato obligatorio, lanza
un error antes de que se guarde nada en la base de datos.

**NotificadorFactory** (patrón Factory) — vive en
infra/notificador_factory.py. Decide si notificar por consola (mientras
desarrollamos) o por email real (en producción), según la variable de
entorno ENV_TYPE. La ventaja es que ni la vista ni el service necesitan
saber cuál de las dos se está usando.

## Diagrama

<img width="2720" height="1880" alt="flujo_view_service_builder_factory (1)" src="https://github.com/user-attachments/assets/e3d0bd30-dfb5-4896-8554-2a332ac4eda7" />


## Por qué esto es mejor

La vista (CrearOrdenView) quedó con menos de 15 líneas y sin ninguna
regla de negocio adentro. Si mañana cambia la forma de calcular el
total, solo se toca el Builder. Si cambia el proveedor de email, solo
se toca la Factory. Nada de esto obliga a tocar la vista.

## Justificación de la estructura de carpetas

El proyecto separa el código en capas siguiendo el principio de
Responsabilidad Única (SRP) y buscando bajo acoplamiento:

- views.py: capa de presentación. Solo traduce HTTP <-> llamadas al
  Service. No contiene cálculos ni validaciones de negocio.
- serializers.py: capa de presentación. Define qué datos entran y
  salen de la API, separando el formato de entrada del de salida.
- services.py: capa de aplicación. Orquesta el flujo completo de un
  caso de uso (crear una orden), coordinando al Builder, al modelo y
  a la Factory, dentro de una transacción atómica.
- domain/: capa de dominio. Contiene las reglas de negocio puras
  (OrdenBuilder), sin ninguna dependencia de Django REST Framework
  ni de HTTP. Podría reutilizarse en un contexto distinto (una tarea
  en segundo plano, un comando de consola) sin cambios.
- infra/: capa de infraestructura. Contiene las implementaciones
  concretas de dependencias externas (NotificadorFactory), que
  podrían cambiar de proveedor sin afectar ninguna otra capa.

Esta separación permite que, si el día de mañana cambia el framework
web, el proveedor de notificaciones, o la forma de calcular precios,
el cambio quede aislado en una sola capa.

## Diagrama de secuencia — Crear orden

Vista (CrearOrdenView)
  -> Serializer valida la entrada (direccion_envio)
  -> OrdenService.crear_orden_desde_carrito()
       -> OrdenBuilder: valida disponibilidad y arma los datos
       -> Orden.objects.create()
       -> LineaOrden.objects.create() por cada instrumento
       -> Marca cada Instrumento como "vendido"
       -> Pago.objects.create()
       -> Envio.objects.create()
       -> NotificadorFactory.crear() -> notifica al comprador
  -> Serializer de salida arma la respuesta JSON
  -> Vista responde 201 (éxito), 400 (datos inválidos) o 409 (instrumento no disponible)

Todo el bloque dentro de OrdenService corre dentro de una transacción
atómica: si algo falla a mitad de camino, no queda ningún dato a medias
guardado en la base de datos.

## Preparación para un API Gateway

El sistema está diseñado pensando en que, más adelante, pueda vivir
detrás de un API Gateway (Kong, AWS API Gateway, Nginx, etc.):

- Toda la comunicación es JSON puro sobre HTTP, sin dependencias de
  sesiones de navegador para la lógica de negocio.
- Los códigos de estado HTTP son estándar y consistentes (200, 201,
  400, 404, 409), lo que permite que un Gateway tome decisiones de
  enrutamiento o reintento basadas en ellos sin lógica adicional.
- Las rutas están organizadas por dominio (ordenes/instrumentos/,
  ordenes/crear-orden/), lo que facilita que un Gateway las mapee a
  distintos microservicios en el futuro (ej. un servicio de Catálogo
  separado de un servicio de Ventas), siguiendo la misma agrupación
  modular planteada en el "Strangler Test" del diseño original.
- La capa de dominio (OrdenBuilder) no depende de Django ni de DRF,
  por lo que podría migrarse a otro framework o servicio sin tocar
  las reglas de negocio.
