# Patrones Estructurales: Adapter y Facade

Este repositorio acompana una clase de **Analisis y Diseno Orientado a Objetos** sobre patrones estructurales.

## Teoria

Los patrones estructurales describen formas de organizar clases y objetos para construir soluciones mas grandes sin aumentar innecesariamente el acoplamiento.

Su objetivo principal es:

- simplificar la colaboracion entre objetos,
- mejorar la reutilizacion de componentes,
- facilitar el mantenimiento,
- hacer mas flexible la evolucion del sistema.

### Adapter

El patron `Adapter` permite que dos clases con interfaces incompatibles trabajen juntas.

- Se usa cuando ya existe una clase util, pero su interfaz no coincide con lo que espera el cliente.
- Su proposito principal es la **compatibilidad**.
- Actua como un traductor entre el cliente y el objeto existente.

### Facade

El patron `Facade` ofrece una interfaz mas simple para interactuar con un conjunto de clases o subsistemas.

- Se usa cuando el cliente tendria que coordinar demasiados objetos o pasos.
- Su proposito principal es la **simplicidad**.
- Actua como un punto de entrada de alto nivel que organiza el trabajo interno.

### Diferencia clave

- `Adapter` traduce una interfaz.
- `Facade` simplifica el acceso a un sistema complejo.

## Estructura del repositorio

```text
patrones-estructurales-adapter-facade-alumnos/
|-- ejemplos/
|   |-- README.md
|   |-- adapter_ejemplo.py
|   `-- facade_ejemplo.py
|-- ejercicio/
|   |-- README.md
|   `-- tienda_online_base.py
`-- .gitignore
```

