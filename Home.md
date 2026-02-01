# Arcanic Mediator

A high-performance, modular mediator pattern implementation for .NET that provides clean separation of concerns through Command Query Responsibility Segregation (CQRS) and event-driven architecture.

## What is Arcanic Mediator?

Arcanic Mediator is a comprehensive implementation of the **Mediator Pattern** specifically designed for modern .NET applications. It acts as a central communication hub that decouples your application components by eliminating direct dependencies between objects, promoting loose coupling and high cohesion.

### The Problem It Solves

In traditional applications, components often have tight coupling - controllers directly call services, services directly invoke repositories, and business logic becomes scattered across multiple layers. This leads to:

- **Tight Coupling**: Components are hard to test, modify, or replace independently
- **Scattered Business Logic**: Domain logic spreads across controllers, services, and other layers
- **Cross-Cutting Concerns**: Logging, validation, caching, and authorization logic gets duplicated
- **Difficult Testing**: Complex dependency chains make unit testing challenging
- **Poor Scalability**: Adding new features requires touching multiple existing components

### The Solution: Mediator + CQRS + Events

Arcanic Mediator solves these problems by implementing a **message-based architecture** that separates:

#### 🔧 **Commands** (Write Operations)
Commands represent **intent to change state** in your application. They encapsulate all the data needed to perform a write operation and are handled by exactly one handler.

```csharp
// Intent: "Create a new product"
public class CreateProductCommand : ICommand<int>
{
    public string Name { get; set; } = string.Empty;
    public decimal Price { get; set; }
}
```

#### 🔍 **Queries** (Read Operations)  
Queries represent **requests for data** without side effects. They follow the principle that reading data should not modify the system state.

```csharp
// Request: "Get product details by ID"
public class GetProductQuery : IQuery<ProductDto>
{
    public int ProductId { get; set; }
}
```

#### 📢 **Events** (Domain Events)
Events represent **things that have happened** in your domain. They enable reactive programming and allow multiple handlers to respond to the same domain event.

```csharp
// Fact: "A product was created"
public class ProductCreatedEvent : IEvent
{
    public int ProductId { get; set; }
    public string Name { get; set; } = string.Empty;
    public DateTime CreatedAt { get; set; }
}
```

### Key Architectural Benefits

#### 🎯 **Single Responsibility Principle**
Each handler has one job - handle a specific command, query, or event. This makes code easier to understand, test, and maintain.

#### 🔀 **Separation of Concerns**
- **Controllers**: Only responsible for HTTP concerns (routing, model binding, status codes)
- **Handlers**: Contain pure business logic
- **Pipeline Behaviors**: Handle cross-cutting concerns (logging, validation, caching)
- **Events**: Enable reactive side effects without coupling

#### 🧪 **Testability**
With the mediator pattern, you can easily mock the mediator interface and test your controllers and handlers in isolation.

```csharp
// Easy to test - just mock ICommandMediator
public class ProductControllerTests
{
    [Test]
    public async Task CreateProduct_Should_ReturnProductId()
    {
        // Arrange
        var mockMediator = new Mock<ICommandMediator>();
        mockMediator.Setup(m => m.SendAsync(It.IsAny<CreateProductCommand>()))
                   .ReturnsAsync(123);
        
        // Act & Assert
        var controller = new ProductController(mockMediator.Object);
        var result = await controller.CreateProduct(new CreateProductCommand());
        
        Assert.AreEqual(123, result);
    }
}
```

#### 🔧 **Flexibility & Extensibility**
- **Add new features** without modifying existing code
- **Swap implementations** easily (e.g., different data stores)
- **Add cross-cutting concerns** via pipeline behaviors without touching business logic

### What Makes Arcanic Mediator Different

#### 📦 **Modular Architecture**
Unlike monolithic mediator libraries, Arcanic Mediator is split into focused packages:
- Only include what you need (Commands, Queries, Events)
- Separate abstraction packages for clean dependency management
- Independent versioning and updates

#### ⚡ **High Performance**
- **Cached Dispatchers**: Eliminates reflection overhead after initial setup
- **Efficient Message Routing**: Direct handler resolution without runtime discovery
- **Minimal Allocations**: Optimized for low garbage collection pressure

#### 🎨 **Clean Type System**
- **Strongly Typed**: Compile-time safety with generic constraints
- **Intuitive Interfaces**: `ICommand`, `IQuery<T>`, `IEvent` - self-documenting code
- **Dedicated Mediators**: `ICommandMediator`, `IQueryMediator`, `IEventPublisher`

#### 🔀 **Advanced Pipeline System**
Five levels of pipeline behaviors for different concerns:
- **Generic Pipelines**: Apply to all message types (metrics, global error handling)
- **Request Pipelines**: Apply to commands and queries (authorization, validation)
- **Type-Specific Pipelines**: Command, Query, or Event specific behaviors
- **Pre/Post Handlers**: Built-in support for cross-cutting concerns
- **Execution Order**: Predictable, configurable pipeline execution

### Real-World Impact

#### Before Arcanic Mediator
```csharp
[HttpPost]
public async Task<IActionResult> CreateProduct(CreateProductRequest request)
{
    // Validation mixed with controller logic
    if (string.IsNullOrEmpty(request.Name))
        return BadRequest("Name required");
        
    // Direct service dependency
    var product = await _productService.CreateAsync(request.Name, request.Price);
    
    // Side effects directly in controller
    await _emailService.SendProductCreatedEmailAsync(product.Id);
    await _auditService.LogAsync($"Product {product.Id} created");
    
    return Ok(product.Id);
}
```

#### After Arcanic Mediator
```csharp
[HttpPost]
public async Task<IActionResult> CreateProduct(CreateProductCommand command)
{
    // Clean, focused controller - just route the message
    var productId = await _mediator.SendAsync(command);
    return Ok(productId);
}

// Validation happens in pipeline behavior
// Business logic in dedicated handler  
// Side effects via domain events
// Audit/logging via pipeline behaviors
```

### When to Use Arcanic Mediator

✅ **Perfect For:**
- **Clean Architecture** implementations
- **Domain-Driven Design** applications
- **Microservices** with clear boundaries
- **Applications with complex business logic**
- **Teams that value testability and maintainability**
- **Systems requiring audit trails and monitoring**

❌ **Consider Alternatives For:**
- **Simple CRUD applications** with minimal business logic
- **Prototypes or proof-of-concept** projects
- **Very small applications** (< 10 endpoints)
- **Teams unfamiliar with CQRS concepts**

Arcanic Mediator transforms how you build .NET applications by providing a clean, maintainable, and performant foundation for implementing complex business logic while keeping your code organized and testable.
