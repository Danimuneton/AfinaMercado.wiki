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
