# Comparación entre Programación Tradicional y POO en Python

**Estudiante:** Nathaly Lizbeth Sarango Troncos
**Asignatura:** Programación Orientada a Objetos – Semana 3

## Descripción de los programas

Ambos programas resuelven el mismo problema: registrar y mostrar la información básica de una mascota (nombre, especie y edad).

### 1. Programación Tradicional (`programacion_tradicional/tradicional.py`)
Utiliza únicamente variables y funciones. Las funciones `registrar_mascota()` y `mostrar_informacion()` solicitan los datos por teclado y los muestran de forma organizada. No usa clases ni objetos.

### 2. Programación Orientada a Objetos (`programacion_poo/`)
- `mascota.py`: define la clase `Mascota` con los atributos `nombre`, `especie` y `edad`, y los métodos `mostrar_informacion()` y `hacer_sonido()`.
- `main.py`: crea dos objetos de la clase `Mascota` y ejecuta sus métodos.

## Estructura del repositorio

```
├── programacion_tradicional/
│   └── tradicional.py
├── programacion_poo/
│   ├── main.py
│   └── mascota.py
└── README.md
```

## Cómo ejecutar

```bash
python programacion_tradicional/tradicional.py
python programacion_poo/main.py
```

## Reflexión: diferencias entre Programación Tradicional y POO

En la programación tradicional los datos (nombre, especie, edad) son variables sueltas que se pasan de una función a otra. Funciona bien para un problema pequeño, pero si hubiera varias mascotas habría que manejar muchas variables o listas paralelas, y el código se volvería difícil de mantener.

En la POO, los datos y el comportamiento se agrupan en una sola unidad: la clase `Mascota`. Cada objeto guarda sus propios atributos y sabe cómo mostrarse o hacer su sonido, lo que permite crear varias mascotas fácilmente. Además, la abstracción oculta los detalles internos y deja el código más ordenado, reutilizable y fácil de ampliar (por ejemplo, agregando nuevos métodos o clases hijas).

En conclusión, la programación tradicional es más directa para tareas simples, mientras que la POO ofrece mejor organización y escalabilidad a medida que el programa crece.
