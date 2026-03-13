# Common Architectural Patterns

Architectural patterns are high-level structural and organizational solutions to common problems in software architecture. They define the overall structure of a system and how components interact.

## Most Common Architectural Patterns

### 1. Layered Architecture (n-tier)

- **Description**: Organizes application into hierarchical layers (e.g., presentation, business logic, data access)
- **Use Cases**: Traditional enterprise applications, web applications
- **Pros**: Clear separation of concerns, easy to understand and maintain
- **Cons**: Can lead to performance issues due to layer hopping

### 2. Client-Server Architecture

- **Description**: Divides the system into clients that request services and servers that provide them
- **Use Cases**: Web applications, networked applications
- **Variants**: Two-tier, three-tier, n-tier

### 3. Microservices Architecture

- **Description**: Structures application as a collection of loosely coupled, independently deployable services
- **Use Cases**: Large-scale distributed systems, scalable web applications
- **Pros**: Scalability, technology diversity, fault isolation
- **Cons**: Complexity in orchestration, network latency

### 4. Event-Driven Architecture (EDA)

- **Description**: Systems respond to events using asynchronous communication between components
- **Use Cases**: Real-time systems, streaming platforms, IoT applications
- **Components**: Event producers, event channels, event consumers
- **Pros**: High scalability, responsiveness, loose coupling
- **Cons**: Complexity in debugging and testing

### 5. Model-View-Controller (MVC)

- **Description**: Separates application into three interconnected components:
  - **Model**: Data and business logic
  - **View**: User interface
  - **Controller**: Handles input and updates model/view
- **Use Cases**: Web applications, desktop applications
- **Variants**: MVP (Model-View-Presenter), MVVM (Model-View-ViewModel)

### 6. Pipe and Filter Architecture

- **Description**: Components (filters) process data and pass it through channels (pipes)
- **Use Cases**: Data processing pipelines, command-line tools
- **Pros**: Reusability, composability
- **Cons**: Overhead from data transformation between filters

### 7. Microkernel Architecture

- **Description**: Minimal core system with optional plug-in components
- **Use Cases**: Operating systems, IDEs, enterprise applications
- **Pros**: Extensibility, flexibility
- **Cons**: Complex communication mechanisms

### 8. Service-Oriented Architecture (SOA)

- **Description**: Application composed of loosely coupled, reusable services
- **Use Cases**: Enterprise integration, legacy system modernization
- **Vs Microservices**: SOA services are typically larger and more coarse-grained

### 9. Repository Architecture (Data-Centered)

- **Description**: Central data store accessed by all components
- **Use Cases**: Database applications, content management systems
- **Variants**: Repository pattern (abstracted data access)

### 10. CQRS (Command Query Responsibility Segregation)

- **Description**: Separates read (query) and write (command) operations into different models
- **Use Cases**: High-performance read systems, event-sourced applications
- **Pros**: Optimized reads and writes, scalability
- **Cons**: Added complexity, eventual consistency

### 11. Domain-Driven Design (DDD)

- **Description**: Architecture centered around the domain and business logic
- **Key Concepts**: Bounded contexts, entities, value objects, domain events
- **Use Cases**: Complex business applications with rich domain logic

### 12. Hexagonal Architecture (Ports and Adapters)

- **Description**: Isolates core domain logic from external concerns (UI, databases, frameworks)
- **Components**: Core domain, ports (interfaces), adapters (implementations)
- **Use Cases**: Clean architecture, complex business applications

### 13. Orchestrator Architecture

- **Description**: Central component coordinates tasks across distributed services
- **Use Cases**: Microservices orchestration, workflow management

### 14. Choreography Architecture

- **Description**: Distributed decision-making where services react to events
- **Use Cases**: Event-driven microservices, decentralized systems

### 15. Blackboard Architecture

- **Description**: Multiple independent knowledge sources contribute to solving a problem
- **Use Cases**: AI systems, pattern recognition, speech recognition

## Architecture Selection Factors

When choosing an architectural pattern, consider:

- **Scalability requirements**
- **Performance constraints**
- **Team size and expertise**
- **System complexity**
- **Maintenance and evolution needs**
- **Deployment environment**

## Hybrid Architectures

Modern systems often combine multiple architectural patterns:

- **Layered + Microservices**: Layers within each microservice
- **Event-Driven + CQRS**: For high-performance systems
- **Hexagonal + DDD**: For clean, maintainable domain logic

## Architectural Patterns vs Design Patterns for Libraries

### When Building a Library: Architecture vs Design Decisions

#### The Key Question

When building a library, you typically focus on **design patterns** rather than architectural patterns because:

| Aspect          | Architectural Patterns       | Design Patterns                     |
| --------------- | ---------------------------- | ----------------------------------- |
| **Scope**       | Complete application/system  | Reusable components/modules         |
| **Deployment**  | System-wide considerations   | API-level abstractions              |
| **Flexibility** | Hard to change once deployed | Easy for library consumers to adapt |

#### Why Libraries Typically Don't Use Architectural Patterns

1. **Not a standalone system**: Libraries are components, not complete applications
2. **Consumer's choice**: The application using your library decides the architecture
3. **Limited scope**: Libraries usually solve specific, narrow problems

#### Design Patterns Commonly Used in Libraries

| Pattern            | Purpose                       | Library Examples                         |
| ------------------ | ----------------------------- | ---------------------------------------- |
| **Factory**        | Object creation               | `new Logger()`, `createClient()`         |
| **Builder**        | Step-by-step construction     | Request builders, configuration          |
| **Singleton**      | Single instance               | Global config, logger instances          |
| **Observer/Event** | Async notifications           | Event emitters, callbacks                |
| **Strategy**       | Interchangeable algorithms    | Middleware, plugins                      |
| **Decorator**      | Add functionality dynamically | HTTP middleware, logging wrappers        |
| **Facade**         | Simplify complex subsystems   | High-level API over low-level operations |

#### Example: Building a Logging Library

**Approach**: Use design patterns, not architecture

```typescript
// Facade pattern for simple API
class Logger {
  private constructor(private transport: Transport) {}

  static create(config: LoggerConfig): Logger {
    // Factory pattern
    const transport = new ConsoleTransport(); // Strategy selection
    return new Logger(transport);
  }

  info(message: string) {
    this.transport.log("INFO", message); // Strategy pattern
  }
}

// Observer pattern for listeners
interface LogListener {
  onLog(entry: LogEntry): void;
}

// Strategy pattern for transports
interface Transport {
  log(level: string, message: string): void;
}
class ConsoleTransport implements Transport {
  /* ... */
}
class FileTransport implements Transport {
  /* ... */
}
```

#### When a Library _Might_ Have Architecture

1. **Large frameworks** (e.g., Express.js, Spring Framework)
2. **Plugin systems** with extension points
3. **Middleware architectures** (e.g., HTTP frameworks)
4. **CLI tools** with composable commands

Even then, it's often an _internal_ architecture that users don't need to know about.

#### Rule of Thumb

| Component Type  | Primary Focus                         |
| --------------- | ------------------------------------- |
| **Library**     | Design patterns, clean API            |
| **Application** | Architectural patterns                |
| **Framework**   | Both architecture and design patterns |

#### Bottom Line for Library Building

For a typical library:

1. **Focus on design patterns** - they solve component-level problems
2. **Keep architecture internal** - expose only what users need
3. **Prioritize API ergonomics** - good design patterns enable this
4. **Follow SOLID principles** - they bridge design and architecture

Only consider architectural patterns if your library is actually a framework with its own runtime and execution model.
