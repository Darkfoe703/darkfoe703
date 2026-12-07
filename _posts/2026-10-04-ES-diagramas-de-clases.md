---
layout: post
permalink: blog/:title
highlighter: rouge
title: "Diagramas de Clases: Guía Práctica con PlantUML"
date: 2026-10-04 10:00:00 -0300
image: assets/images/posts/class-diagrams.webp
image-alt: "Diagramas de Clases con PlantUML"
categories: tips develop production practices OOP UML PlantUML
excerpt: "Qué son los diagramas de clases, cómo se hacen y para qué sirven en el diseño orientado a objetos. Ejemplos prácticos con sintaxis PlantUML."
languaje: spanish
related: /blog/EN-class-diagrams-plantuml
published: true
---

[English version]({{ site.url }}/blog/EN-class-diagrams-plantuml)

![Diagramas de Clases]({{ site.url }}/assets/images/posts/class-diagrams.webp)

Los diagramas de clases son una de las herramientas más fundamentales en el diseño de software orientado a objetos. Proporcionan un **plano visual** de la estructura de tu sistema, mostrando clases, sus atributos, métodos y las relaciones entre ellas. Piensa en un diagrama de clases como el plano arquitectónico de una casa: antes de escribir una sola línea de código, puedes ver cómo interactuarán tus objetos, detectar fallos de diseño temprano y comunicar tu diseño a compañeros o docentes.

En este post exploraremos qué son los diagramas de clases, por qué son valiosos, cómo leerlos y crearlos, y usaremos **PlantUML** — una herramienta basada en texto que permite escribir diagramas como código — para que puedas versionar tus diagramas junto con tu código fuente.

### ¿Qué es un Diagrama de Clases?

Un diagrama de clases es un tipo de **diagrama de estructura estática** en UML (Unified Modeling Language). Muestra las **clases** de un sistema, sus **atributos** (datos), **métodos** (comportamiento) y las **relaciones** entre clases. A diferencia de los diagramas de secuencia o actividad que muestran *cómo* suceden las cosas en el tiempo, un diagrama de clases muestra *qué* existe y *cómo está conectado* — el esqueleto de tu aplicación.

Para estudiantes que aprenden POO, los diagramas de clases son el puente entre "tengo una idea" y "tengo código funcionando". Te obligan a pensar en responsabilidades, encapsulamiento y relaciones antes de perderte en la sintaxis.

### Elementos Básicos de un Diagrama de Clases

Cada clase en un diagrama se representa como un rectángulo dividido en tres compartimentos:

| Compartimento | Contenido | Ejemplo |
|---------------|---------|---------|
| **Superior** | Nombre de la clase (negrita, centrado) | `Juego` |
| **Medio** | Atributos (visibilidad nombre: tipo) | `- _precio: float`<br>`+ titulo: string` |
| **Inferior** | Métodos (visibilidad nombre(params): retorno) | `+ obtener_precio(): float`<br>`+ calcular_precio_final(): float` |

**Símbolos de visibilidad:**
- `+` público (public)
- `-` privado (private)
- `#` protegido (protected)
- `~` paquete (default)

> **Nota**: En Python usamos `_precio` (convención) para "protegido" y `__precio` para "privado", pero en UML usamos `#` y `-` respectivamente.

### Relaciones: Las Líneas Que Importan

El poder de los diagramas de clases está en las **relaciones** entre clases. Aquí están las cuatro que más usarás:

| Relación | Símbolo | Significado | Ejemplo |
|----------|---------|-------------|---------|
| **Herencia** (Generalización) | `<|--` | "Es un" — hijo ES UN padre | `JuegoFisico <|-- Juego` |
| **Asociación** | `--` | "Tiene un" — conoce, usa | `Jugador -- Juego` |
| **Agregación** | `o--` | "Tiene un" (débil, ciclo de vida compartido) | `Biblioteca o-- Libro` |
| **Composición** | `*--` | "Posee un" (fuerte, ciclo de vida ligado) | `Casa *-- Habitacion` |

> **Regla práctica**: Si borrar el padre debe borrar al hijo → **Composición** (`*--`). Si el hijo puede existir independientemente → **Agregación** (`o--`) o **Asociación** simple (`--`).

### PlantUML: Diagramas Como Código

PlantUML permite escribir diagramas en texto plano y renderizarlos a PNG, SVG o ASCII. No hay que arrastrar cajas — solo se escribe. Se instala con `pip install plantuml` (requiere Java) o se usa el [servidor online](https://www.plantuml.com/plantuml/uml/).

#### Ejemplo: La Jerarquía de Videojuegos del TP3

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

**Resultado:** Un diagrama limpio mostrando `Juego` como padre, dos hijos heredando, con todos los atributos y métodos visibles. El `note` añade contexto sobre el método polimórfico.

### Un Mini-Sistema Completo: Gestión de Biblioteca

Veamos un ejemplo más rico con varios tipos de relaciones:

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

Aquí ves:
- **Composición** (`*--`): `Biblioteca` posee `Libro` y `Usuario` — si la biblioteca cierra, ellos van con ella.
- **Asociación** (`--`): `Usuario` conoce `Libro` para prestarlo, pero no lo posee.

### Cómo Crear Tu Propio Diagrama de Clases (Paso a Paso)

1. **Lista tus sustantivos** del dominio del problema: "videojuego", "consola", "clave", "precio", "stock" → estos se convierten en clases o atributos.
2. **Identifica relaciones "es un"** → herencia. "Juego físico ES UN juego" → herencia.
3. **Identifica relaciones "tiene un"** → asociación/agregación/composición. "Juego TIENE precio" → atributo. "Biblioteca TIENE libros" → composición.
4. **Define responsabilidades**: ¿Qué datos guarda cada clase? ¿Qué puede hacer? → atributos y métodos.
5. **Aplica encapsulamiento**: Marca datos internos como privados/protegidos (`-`, `#`), expón solo lo necesario (`+`).
6. **Dibújalo en PlantUML** → renderiza → revisa → itera.

> **Tip pro**: Empezá en papel. Cajas y flechas en pizarra o cuaderno son más rápidas para explorar. Una vez que la estructura se siente sólida, transcribí a PlantUML para documentar.

### Por Qué Esto Importa para tu TP

Para el **TP3 Integrador**, se les pide diseñar una jerarquía de clases antes de codear. Un diagrama de clases ayuda a:
- Verificar que tenés **al menos un padre + dos hijos** (requisito 1)
- Confirmar que existen **métodos polimórficos** en el padre y se sobrescriben en los hijos (requisito 2)
- Asegurar **atributos encapsulados** con getters/setters (requisito 3)
- Planear la **serialización JSON** (`to_dict`/`from_dict`) por clase
- Detectar piezas faltantes **antes** de escribir Python

Un diagrama bien hecho vale horas de refactor.

### PlantUML: Hoja de Referencia Rápida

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

Guardá como `.puml` o `.plantuml`, renderizá con `plantuml archivo.puml`, incrustá el PNG en tu README o docs.

### Reflexión Final

Los diagramas de clases no son burocracia — son **herramientas de pensamiento**. El acto de dibujarlos fuerza claridad. Cuando no podés decidir dónde va un método, o si una relación es agregación o composición, el diagrama hace visibles los trade-offs.

Para tu TP: dedicá 20 minutos a un diagrama, guardalo como `diagrama.puml` en tu repo, e incluí el PNG renderizado en tu `README.md`. Tu yo del futuro (y tu docente) te lo van a agradecer.

o/