# Ejercicio

En este ejercicio los alumnos deben aplicar `Adapter` y `Facade` en un escenario de tienda en linea.

## Contexto

El sistema de compra depende de tres areas:

- inventario,
- pagos,
- envios.

Ademas, la pasarela de pago disponible es `StripeLegacy`, cuya interfaz no coincide con la interfaz estandar de pagos de la tienda.

## Objetivo

Completar el archivo `tienda_online_base.py` para:

1. crear un `StripeAdapter` que implemente `InterfazPago`,
2. adaptar la llamada hacia `StripeLegacy`,
3. crear una `CompraFacade` que coordine inventario, pago y envio,
4. ejecutar el flujo completo de compra desde un unico punto de entrada.

## Que se espera del alumno

- identificar donde aplicar `Adapter`,
- identificar donde aplicar `Facade`,
- completar los metodos marcados con `TODO`,
- probar la ejecucion final del flujo.

## Ejecucion

Desde la raiz del repositorio:

```bash
python .\ejercicio\tienda_online_base.py
```

Al inicio el archivo lanza `NotImplementedError`. La meta es reemplazar esas partes con la implementacion del alumno.
