# Getting Started with Arcanic Mediator

Welcome to Arcanic Mediator! This guide will help you get up and running with a high-performance, modular mediator pattern implementation for .NET that provides clean separation of concerns through CQRS and event-driven architecture.

## Prerequisites

- .NET 8, .NET 9, or .NET 10
- A .NET project (Web API, Console App, etc.)

## Installation

Install only the packages you need for your application:

```bash
# For command handling (write operations)
dotnet add package Arcanic.Mediator.Command

# For query handling (read operations)  
dotnet add package Arcanic.Mediator.Query

# For event publishing (notifications)
dotnet add package Arcanic.Mediator.Event
```

## Quick Setup

### 1. Configure Services

Add Arcanic Mediator to your `Program.cs`:

```csharp
using Arcanic.Mediator;
using Arcanic.Mediator.Command;
using Arcanic.Mediator.Query;
using Arcanic.Mediator.Event;
using System.Reflection;

var builder = WebApplication.CreateBuilder(args);

// Add Arcanic Mediator with the modules you need
builder.Services.AddArcanicMediator()
    .AddCommands(Assembly.GetExecutingAssembly())
    .AddQueries(Assembly.GetExecutingAssembly())
    .AddEvents(Assembly.GetExecutingAssembly());

var app = builder.Build();
```

### 2. Create Your First Command

**Define the command:**
```csharp
using Arcanic.Mediator.Command.Abstractions;

public class CreateUserCommand : ICommand<int>
{
    public string Name { get; set; } = string.Empty;
    public string Email { get; set; } = string.Empty;
}
```

**Create the handler:**
```csharp
using Arcanic.Mediator.Command.Abstractions.Handler;

public class CreateUserCommandHandler : ICommandHandler<CreateUserCommand, int>
{
    public async Task<int> HandleAsync(CreateUserCommand request, CancellationToken cancellationToken = default)
    {
        // Your business logic here
        Console.WriteLine($"Creating user: {request.Name} ({request.Email})");
        
        // Return the new user ID
        return await Task.FromResult(123);
    }
}
```

### 3. Create Your First Query

**Define the query:**
```csharp
using Arcanic.Mediator.Query.Abstractions;

public class GetUserQuery : IQuery<UserDto>
{
    public int Id { get; set; }
}

public record UserDto(int Id, string Name, string Email);
```

**Create the handler:**
```csharp
using Arcanic.Mediator.Query.Abstractions.Handler;

public class GetUserQueryHandler : IQueryHandler<GetUserQuery, UserDto>
{
    public async Task<UserDto> HandleAsync(GetUserQuery request, CancellationToken cancellationToken = default)
    {
        // Your data access logic here
        return await Task.FromResult(new UserDto(request.Id, "John Doe", "john@example.com"));
    }
}
```

### 4. Use in Your Controller

```csharp
using Microsoft.AspNetCore.Mvc;
using Arcanic.Mediator.Command.Abstractions;
using Arcanic.Mediator.Query.Abstractions;

[ApiController]
[Route("[controller]")]
public class UsersController : ControllerBase
{
    private readonly ICommandMediator _commandMediator;
    private readonly IQueryMediator _queryMediator;

    public UsersController(ICommandMediator commandMediator, IQueryMediator queryMediator)
    {
        _commandMediator = commandMediator;
        _queryMediator = queryMediator;
    }

    [HttpGet("{id}")]
    public async Task<UserDto> GetUser(int id)
    {
        return await _queryMediator.SendAsync(new GetUserQuery { Id = id });
    }

    [HttpPost]
    public async Task<int> CreateUser(CreateUserCommand command)
    {
        return await _commandMediator.SendAsync(command);
    }
}
```

### 5. Test Your Setup

Run your application and test the endpoints:

```bash
# Get a user
curl https://localhost:7071/users/123

# Create a user
curl -X POST https://localhost:7071/users \
  -H "Content-Type: application/json" \
  -d '{"name": "Jane Doe", "email": "jane@example.com"}'
```

## What You've Accomplished

? **Installed** Arcanic Mediator packages  
? **Configured** dependency injection  
? **Created** your first command and query handlers  
? **Built** a clean API with CQRS separation  
? **Tested** your implementation  

## Next Steps

Now that you have the basics working, explore these advanced features:

- **[Events and Domain Events](Events-Guide)** - Publish and handle domain events
- **[Pipeline Behaviors](Pipeline-Behaviors)** - Add cross-cutting concerns like logging, caching, and validation
- **[Pre and Post Handlers](Pre-Post-Handlers)** - Implement validation and notification logic
- **[Advanced Configuration](Configuration)** - Customize service lifetimes and other settings
- **[Performance Optimization](Performance-Tips)** - Best practices for high-performance applications

## Common Patterns

### Command with Event Publishing

```csharp
public class CreateUserCommandHandler : ICommandHandler<CreateUserCommand, int>
{
    private readonly IEventPublisher _eventPublisher;

    public CreateUserCommandHandler(IEventPublisher eventPublisher)
    {
        _eventPublisher = eventPublisher;
    }

    public async Task<int> HandleAsync(CreateUserCommand request, CancellationToken cancellationToken = default)
    {
        // Create user logic
        var userId = 123;
        
        // Publish domain event
        await _eventPublisher.PublishAsync(new UserCreatedEvent 
        { 
            UserId = userId, 
            Name = request.Name,
            Email = request.Email 
        }, cancellationToken);
        
        return userId;
    }
}
```

### Query with Caching (using Pipeline Behavior)

```csharp
// This will be automatically cached when you add the caching pipeline behavior
public class GetUserQueryHandler : IQueryHandler<GetUserQuery, UserDto>
{
    public async Task<UserDto> HandleAsync(GetUserQuery request, CancellationToken cancellationToken = default)
    {
        // This result will be cached automatically
        return await GetUserFromDatabaseAsync(request.Id);
    }
}
```

## Need Help?

- ?? **[Full Documentation](https://github.com/arcanic-kit/Mediator)** - Complete feature reference
- ?? **[Sample Projects](https://github.com/arcanic-kit/Mediator/tree/main/samples)** - Working examples  
- ?? **[Report Issues](https://github.com/arcanic-kit/Mediator/issues)** - Bug reports and feature requests
- ?? **[Discussions](https://github.com/arcanic-kit/Mediator/discussions)** - Community support

## Key Benefits You're Getting

??? **Modular** - Install only what you need  
?? **Clean CQRS** - Clear separation between reads and writes  
?? **High Performance** - Cached dispatchers and minimal overhead  
?? **DI Ready** - First-class dependency injection support  
?? **Type Safe** - Strong typing with compile-time safety  