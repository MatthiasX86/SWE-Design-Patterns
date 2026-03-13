## Design Patterns vs Architectural Patterns

| Aspect      | Design Patterns                                              | Architectural Patterns                                  |
| ----------- | ------------------------------------------------------------ | ------------------------------------------------------- |
| **Scope**   | Individual classes or objects (low-level)                    | Entire application structure (high-level)               |
| **Purpose** | Solve common problems in class design and object interaction | Solve high-level structural and organizational problems |
| **Scale**   | Small-scale, localized solutions                             | Large-scale system organization                         |

## Categories of Software Patterns

1. **Design Patterns** (GoF patterns)
   - Singleton, Factory, Observer, Strategy, etc.
   - Focus on class/object composition and interaction

2. **Architectural Patterns**
   - MVC, Layered Architecture, Microservices, Event-Driven
   - Focus on system-wide structure and organization

3. **Idioms/Programming Idioms**
   - Language-specific best practices
   - Smaller scale than design patterns

---

## Beyond Patterns: Other Software Design Concepts

In addition to design and architectural patterns, software engineering recognizes several systematic approaches for organizing and constructing code. These are called **Software Design Concepts**—a broad umbrella including patterns, principles, paradigms, idioms, and more. Here are key categories:

### Common Classifications

- **Design Pattern:** Standard solutions to recurring design problems at the code/class/object level.  
  _Examples: Singleton, Observer, Factory, Dependency Injection._

- **Architectural Pattern:** Solutions to structural organization at the system or sub-system level.  
  _Examples: MVC, Microservices, Layered, Event-driven._

- **Framework:** A reusable set of libraries or classes for a software system, often implementing patterns.  
  _Examples: Spring, Django, Angular._

- **(Programming) Principle:** General rules or recommendations for writing good code.  
  _Examples: SOLID, DRY, KISS, YAGNI._

- **Paradigm:** A complete style or approach to programming.  
  _Examples: Object-Oriented, Functional, Procedural._

- **Idiom:** Low-level, language-specific coding techniques (micro-patterns).  
  _Examples: RAII in C++, Python "with" statement for resource management._

- **Methodology / Process:** Project-level workflows for managing software.  
  _Examples: Agile, Waterfall, DevOps._

- **Anti-pattern:** Commonly recurring bad solutions to problems.  
  _Examples: God Object, Spaghetti Code._

- **Toolkit / Library:** Utility collections that support specific features or coding patterns.  
  _Examples: React, Lodash._

- **Specification:** Detailed description of behavior or interfaces to be followed.  
  _Examples: REST, OAuth._

---

### Overview Table

| Category                  | Level            | Focus             | Example            |
| ------------------------- | ---------------- | ----------------- | ------------------ |
| **Design Pattern**        | Code/class       | Problem solution  | Factory, DI        |
| **Architectural Pattern** | System           | structure         | MVC, Microservices |
| **Framework**             | Code/system      | Implementation    | Spring, Rails      |
| **Principle**             | All              | Guideline/Rule    | SOLID, DRY         |
| **Paradigm**              | Language/Program | Programming style | OOP, Functional    |
| **Idiom**                 | Code/Language    | Language-specific | Python “with”      |
| **Anti-Pattern**          | All              | Bad solution      | God Object         |
| **Methodology**           | Process/Project  | Workflow/process  | Agile              |
| **Toolkit/Library**       | Code             | Utility/Support   | jQuery, Lodash     |
| **Specification**         | Code/System      | Protocol/API      | REST, OAuth        |

---

#### Where Does “Structural Code” Fit?

Structural code is most closely related to:

- **Architectural Patterns**
- **Design Patterns**
- **Frameworks** (when they enforce structure)
- **Paradigms** and **Principles**

**Summary:** All these approaches—patterns, frameworks, principles, and more—are often grouped under the umbrella term **Software Design Concepts**. This term is readable, widely accepted, and encompasses patterns, principles, paradigms, idioms, and other structural elements.
