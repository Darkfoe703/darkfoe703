---
layout: post
permalink: blog/:title
highlighter: rouge
title: "Understanding Class Diagrams: A Practical Guide with PlantUML"
date: 2026-10-04 10:00:00 -0300
image: assets/images/posts/class-diagrams.webp
image-alt: "Class Diagrams with PlantUML"
categories: tips develop production practices OOP UML PlantUML
excerpt: "What are class diagrams, how to create them, and why they matter for object-oriented design. Practical examples with PlantUML syntax."
languaje: english
related: /blog/ES-diagramas-de-clases
published: true
---

[Versión en español]({{ site.url }}/blog/ES-diagramas-de-clases)

![Class Diagrams]({{ site.url }}/assets/images/posts/class-diagrams.webp)

Class diagrams are one of the most fundamental tools in object-oriented software design. They provide a visual blueprint of your system's structure, showing classes, their attributes, methods, and the relationships between them. Think of a class diagram as an architectural plan: before you write a single line of code, you can see how your objects will interact, spot design flaws early, and communicate your design to teammates or teachers.

In this post, we'll explore what class diagrams are, why they're valuable, how to read and create them, and we'll use **PlantUML** — a text-based tool that lets you write diagrams as code — so you can version-control your diagrams alongside your source code.

### What is a Class Diagram?

A class diagram is a type of **static structure diagram** in UML (Unified Modeling Language). It shows the **classes** in a system, their **attributes** (data), **methods** (behavior), and the **relationships** between classes. Unlike sequence or activity diagrams that show *how* things happen over time, a class diagram shows *what* exists and *how it's connected* — the skeleton of your application.

For students learning OOP, class diagrams are the bridge between "I have an idea" and "I have working code." They force you to think about responsibilities, encapsulation, and relationships before you get lost in syntax.

### Core Elements of a Class Diagram

Every class in a diagram is represented as a rectangle divided into three compartments:

| Compartment | Content | Example |
|-------------|---------|---------|
| **Top** | Class name (bold, centered) | `Juego` |
| **Middle** | Attributes (visibility name: type) | `- _precio: float`<br>`+ titulo: string` |
| **Bottom** | Methods (visibility name(params): return) | `+ obtener_precio(): float`<br>`+ calcular_precio_final(): float` |

**Visibility symbols:**
- `+` public
- `-` private
- `#` protected
- `~` package (default)

> **Tip**: In Python we use `_precio` (convention) for "protected" and `__precio` for "private", but in UML we use `#` and `-` respectively.

### Relationships: The Lines That Matter

The power of class diagrams lies in the **relationships** between classes. Here are the four you'll use most:

| Relationship | Symbol | Meaning | Example |
|--------------|--------|---------|---------|
| **Inheritance** (Generalization) | `<|--` | "Is a" — child IS A parent | `JuegoFisico <|-- Juego` |
| **Association** | `--` | "Has a" — knows about, uses | `Jugador -- Juego` |
| **Aggregation** | `o--` | "Has a" (weak, shared lifecycle) | `Biblioteca o-- Libro` |
| **Composition** | `*--` | "Owns a" (strong, lifecycle tied) | `Casa *-- Habitacion` |

> **Rule of thumb**: If deleting the parent should delete the child → **Composition** (`*--`). If the child can exist independently → **Aggregation** (`o--`) or simple **Association** (`--`).

### PlantUML: Diagrams as Code

PlantUML lets you write diagrams in plain text and renders them to PNG, SVG, or ASCII. No dragging boxes — just type. Install it via `pip install plantuml` (requires Java) or use the [online server](https://www.plantuml.com/plantuml/uml/).

#### Example: The TP3 Video Game Hierarchy

```plantuml
@startuml
skinparam classAttributeIconSize 0

class Juego {
    # titulo: string
    # _precio: float
    # _stock: int
    + obtener_precio(): float
    + establecer_precio(valor: float): void
    + obtener_stock(): int
    + establecer_stock(valor: int): void
    + calcular_precio_final(): float
    + mostrar_detalle(): string
    + to_dict(): dict
    + from_dict(data: dict): Juego
}

class JuegoFisico {
    - consola: string
    - estado: string
    - con_caja: bool
    + calcular_precio_final(): float
    + mostrar_detalle(): string
    + to_dict(): dict
    + from_dict(data: dict): JuegoFisico
}

class JuegoDigital {
    - plataforma: string
    - _clave_activacion: string
    - tiene_drm: bool
    + obtener_clave_activacion(): string
    + establecer_clave_activacion(valor: string): void
    + calcular_precio_final(): float
    + mostrar_detalle(): string
    + to_dict(): dict
    + from_dict(data: dict): JuegoDigital
}

Juego <|-- JuegoFisico
Juego <|-- JuegoDigital

note right of Juego::calcular_precio_final
  Método base lanza NotImplementedError.
  Cada subclase DEBE sobrescribirlo.
end note

@enduml
```

**Output:** A clean diagram showing `Juego` as parent, two children inheriting, with all attributes and methods visible. The `note` adds context about the polymorphic method.

### A Complete Mini-System: Library Management

Let's see a slightly richer example with multiple relationship types:

```plantuml
@startuml
skinparam classAttributeIconSize 0

class Usuario {
    - _nombre: string
    - _email: string
    - _documento: string
    + obtener_nombre(): string
    + obtener_email(): string
    + prestar(libro: Libro): bool
    + devolver(libro: Libro): void
}

class Libro {
    - _titulo: string
    - _autor: string
    - _isbn: string
    - _disponible: bool
    + obtener_titulo(): string
    + esta_disponible(): bool
    + prestar(): void
    + devolver(): void
}

class Biblioteca {
    - _libros: List<Libro>
    - _usuarios: List<Usuario>
    + agregar_libro(libro: Libro): void
    + registrar_usuario(usuario: Usuario): void
    + buscar_por_titulo(titulo: string): List<Libro>
    + prestar_libro(usuario: Usuario, isbn: string): bool
}

Biblioteca *-- Libro
Biblioteca *-- Usuario
Usuario -- Libro : presta

@enduml
```

Here you see:
- **Composition** (`*--`): `Biblioteca` owns `Libro` and `Usuario` — if the library closes, they go with it.
- **Association** (`--`): `Usuario` knows about `Libro` to borrow it, but doesn't own it.

### How to Create Your Own Class Diagram (Step by Step)

1. **List your nouns** from the problem domain: "videojuego", "consola", "clave", "precio", "stock" → these become classes or attributes.
2. **Identify "is a" relationships** → inheritance. "Juego físico ES UN juego" → inheritance.
3. **Identify "has a" relationships** → association/aggregation/composition. "Juego TIENE precio" → attribute. "Biblioteca TIENE libros" → composition.
4. **Define responsibilities**: What data does each class hold? What can it do? → attributes and methods.
5. **Apply encapsulation**: Mark internal data as private/protected (`-`, `#`), expose only what's needed (`+`).
6. **Draw it in PlantUML** → render → review → iterate.

> **Pro tip**: Start on paper. Boxes and arrows on a whiteboard or notebook are faster for exploration. Once the structure feels solid, transcribe to PlantUML for documentation.

### Why This Matters for Your TP

For the **TP3 Integrador**, you're asked to design a class hierarchy before coding. A class diagram helps you:
- Verify you have **at least one parent + two children** (requirement 1)
- Confirm **polymorphic methods** exist in parent and are overridden in children (requirement 2)
- Ensure **encapsulated attributes** with getters/setters (requirement 3)
- Plan **JSON serialization** (`to_dict`/`from_dict`) per class
- Spot missing pieces **before** you write Python

A well-drawn diagram is worth hours of refactoring.

### PlantUML Quick Reference Card

```plantuml
@startuml
class MiClase {
    - privado: int
    # protegido: string
    + publico: bool
    + metodo(param: tipo): retorno
    + {static} metodo_estatico(): void
}

class Padre
class Hijo
Padre <|-- Hijo

ClaseA -- ClaseB : "usa"
ClaseC o-- ClaseD : "agrega"
ClaseE *-- ClaseF : "compone"

note right of ClaseA : Nota explicativa
@enduml
```

Save as `.puml` or `.plantuml`, render with `plantuml archivo.puml`, embed the PNG in your README or docs.

### Final Thoughts

Class diagrams aren't bureaucracy — they're **thinking tools**. The act of drawing them forces clarity. When you can't decide where a method belongs, or whether a relationship is aggregation or composition, the diagram makes the trade-offs visible.

For your TP: spend 20 minutes on a diagram, save it as `diagrama.puml` in your repo, and include the rendered PNG in your `README.md`. Your future self (and your teacher) will thank you.

o/