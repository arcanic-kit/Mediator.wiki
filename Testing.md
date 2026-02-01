A practical guide for testing Commands, Queries, Events, and their handlers in Arcanic Mediator.

## Table of Contents

- [Overview](#overview)
- [Test Setup](#test-setup)
- [Unit Testing](#unit-testing)
- [Integration Testing](#integration-testing)
- [Performance Testing](#performance-testing)
- [Testing Patterns](#testing-patterns)
- [Best Practices](#best-practices)

## Overview

Testing in Arcanic Mediator involves testing different components:

- **Handlers** - Main business logic
- **Pre/Post Handlers** - Cross-cutting concerns
- **Pipeline Behaviors** - Processing pipeline
- **End-to-End** - Complete request flow

### Testing Strategy

```
Unit Tests → Integration Tests → Performance Tests
    ↓              ↓                ↓
Individual     Component        System
Components     Integration      Performance
```

## Test Setup

### Required Packages

```xml
<PackageReference Include="Microsoft.NET.Test.Sdk" Version="17.8.0" />
<PackageReference Include="xunit" Version="2.6.1" />
<PackageReference Include="xunit.runner.visualstudio" Version="2.5.3" />
<PackageReference Include="Moq" Version="4.20.69" />
<PackageReference Include="FluentAssertions" Version="6.12.0" />
<PackageReference Include="Microsoft.AspNetCore.Mvc.Testing" Version="8.0.0" />
<PackageReference Include="Testcontainers" Version="3.6.0" />
```

### Test Base Class

```csharp
public abstract class TestBase : IDisposable
{
    protected readonly Mock<ILogger> MockLogger = new();
    protected readonly Mock<ICurrentUser> MockCurrentUser = new();
    protected readonly CancellationToken CancellationToken = CancellationToken.None;

    protected TestBase()
    {
        MockCurrentUser.Setup(x => x.UserId).Returns(1);
        MockCurrentUser.Setup(x => x.UserName).Returns("TestUser");
        MockCurrentUser.Setup(x => x.IsAuthenticated).Returns(true);
    }

    public virtual void Dispose()
    {
        // Cleanup if needed
    }
}
```

## Unit Testing

### Testing Command Handlers

```csharp
public class CreateOrderCommandHandlerTests : TestBase
{
    private readonly Mock<IOrderRepository> _mockOrderRepository;
    private readonly Mock<IMapper> _mockMapper;
    private readonly CreateOrderCommandHandler _handler;

    public CreateOrderCommandHandlerTests()
    {
        _mockOrderRepository = new Mock<IOrderRepository>();
        _mockMapper = new Mock<IMapper>();
        _handler = new CreateOrderCommandHandler(_mockOrderRepository.Object, _mockMapper.Object);
    }

    [Fact]
    public async Task Handle_ValidCommand_CreatesOrder()
    {
        // Arrange
        var command = new CreateOrderCommand
        {
            CustomerId = 1,
            Items = [new OrderItem { ProductId = 1, Quantity = 2, UnitPrice = 10.00m }]
        };

        var order = new Order { Id = 1, CustomerId = 1, TotalAmount = 20.00m };
        var orderDto = new OrderDto { Id = 1, CustomerId = 1, TotalAmount = 20.00m };

        _mockOrderRepository.Setup(x => x.AddAsync(It.IsAny<Order>(), CancellationToken))
            .Returns(Task.CompletedTask);
        _mockOrderRepository.Setup(x => x.SaveChangesAsync(CancellationToken))
            .Returns(Task.CompletedTask);
        _mockMapper.Setup(x => x.Map<OrderDto>(It.IsAny<Order>()))
            .Returns(orderDto);

        // Act
        var result = await _handler.HandleAsync(command, CancellationToken);

        // Assert
        result.Should().NotBeNull();
        result.Id.Should().Be(1);
        result.TotalAmount.Should().Be(20.00m);
        _mockOrderRepository.Verify(x => x.AddAsync(It.IsAny<Order>(), CancellationToken), Times.Once);
        _mockOrderRepository.Verify(x => x.SaveChangesAsync(CancellationToken), Times.Once);
    }

    [Fact]
    public async Task Handle_EmptyItems_ThrowsValidationException()
    {
        // Arrange
        var command = new CreateOrderCommand { CustomerId = 1, Items = [] };

        // Act & Assert
        await Assert.ThrowsAsync<ValidationException>(() => 
            _handler.HandleAsync(command, CancellationToken));
    }
}
```

### Testing Query Handlers

```csharp
public class GetOrdersByCustomerQueryHandlerTests : TestBase
{
    private readonly Mock<IOrderRepository> _mockOrderRepository;
    private readonly Mock<IMapper> _mockMapper;
    private readonly GetOrdersByCustomerQueryHandler _handler;

    public GetOrdersByCustomerQueryHandlerTests()
    {
        _mockOrderRepository = new Mock<IOrderRepository>();
        _mockMapper = new Mock<IMapper>();
        _handler = new GetOrdersByCustomerQueryHandler(_mockOrderRepository.Object, _mockMapper.Object);
    }

    [Fact]
    public async Task Handle_ValidQuery_ReturnsOrders()
    {
        // Arrange
        var query = new GetOrdersByCustomerQuery { CustomerId = 1, Page = 1, PageSize = 10 };
        var orders = new List<Order>
        {
            new() { Id = 1, CustomerId = 1, TotalAmount = 100.00m },
            new() { Id = 2, CustomerId = 1, TotalAmount = 200.00m }
        };
        var orderDtos = orders.Select(o => new OrderDto 
        { 
            Id = o.Id, 
            CustomerId = o.CustomerId, 
            TotalAmount = o.TotalAmount 
        }).ToList();

        _mockOrderRepository.Setup(x => x.GetByCustomerPagedAsync(1, 1, 10, CancellationToken))
            .ReturnsAsync((orders, 2));
        _mockMapper.Setup(x => x.Map<IEnumerable<OrderDto>>(orders))
            .Returns(orderDtos);

        // Act
        var result = await _handler.HandleAsync(query, CancellationToken);

        // Assert
        result.Should().NotBeNull();
        result.Items.Should().HaveCount(2);
        result.TotalCount.Should().Be(2);
        result.Page.Should().Be(1);
    }

    [Theory]
    [InlineData(0)]
    [InlineData(-1)]
    public async Task Handle_InvalidPage_ThrowsArgumentException(int page)
    {
        // Arrange
        var query = new GetOrdersByCustomerQuery { CustomerId = 1, Page = page, PageSize = 10 };

        // Act & Assert
        await Assert.ThrowsAsync<ArgumentException>(() => 
            _handler.HandleAsync(query, CancellationToken));
    }
}
```

### Testing Event Handlers

```csharp
public class OrderCreatedEmailHandlerTests : TestBase
{
    private readonly Mock<IEmailService> _mockEmailService;
    private readonly Mock<ICustomerRepository> _mockCustomerRepository;
    private readonly OrderCreatedEmailHandler _handler;

    public OrderCreatedEmailHandlerTests()
    {
        _mockEmailService = new Mock<IEmailService>();
        _mockCustomerRepository = new Mock<ICustomerRepository>();
        _handler = new OrderCreatedEmailHandler(_mockEmailService.Object, _mockCustomerRepository.Object);
    }

    [Fact]
    public async Task Handle_ValidEvent_SendsEmail()
    {
        // Arrange
        var @event = new OrderCreatedEvent
        {
            OrderId = 1,
            CustomerId = 1,
            TotalAmount = 100.00m
        };

        var customer = new Customer { Id = 1, Email = "test@example.com", FirstName = "John" };

        _mockCustomerRepository.Setup(x => x.GetByIdAsync(1, CancellationToken))
            .ReturnsAsync(customer);

        // Act
        await _handler.HandleAsync(@event, CancellationToken);

        // Assert
        _mockEmailService.Verify(x => x.SendOrderConfirmationAsync(
            It.Is<OrderConfirmationEmail>(email => 
                email.ToEmail == "test@example.com" && 
                email.OrderId == 1),
            CancellationToken), Times.Once);
    }

    [Fact]
    public async Task Handle_CustomerNotFound_DoesNotSendEmail()
    {
        // Arrange
        var @event = new OrderCreatedEvent { OrderId = 1, CustomerId = 999 };

        _mockCustomerRepository.Setup(x => x.GetByIdAsync(999, CancellationToken))
            .ReturnsAsync((Customer?)null);

        // Act
        await _handler.HandleAsync(@event, CancellationToken);

        // Assert
        _mockEmailService.Verify(x => x.SendOrderConfirmationAsync(
            It.IsAny<OrderConfirmationEmail>(), It.IsAny<CancellationToken>()), Times.Never);
    }
}
```

### Testing Pre/Post Handlers

```csharp
public class CreateOrderValidationPreHandlerTests : TestBase
{
    private readonly Mock<IValidator<CreateOrderCommand>> _mockValidator;
    private readonly CreateOrderValidationPreHandler _handler;

    public CreateOrderValidationPreHandlerTests()
    {
        _mockValidator = new Mock<IValidator<CreateOrderCommand>>();
        _handler = new CreateOrderValidationPreHandler(_mockValidator.Object);
    }

    [Fact]
    public async Task Handle_ValidCommand_DoesNotThrow()
    {
        // Arrange
        var command = new CreateOrderCommand { CustomerId = 1 };
        _mockValidator.Setup(x => x.ValidateAsync(command, CancellationToken))
            .ReturnsAsync(new ValidationResult());

        // Act & Assert
        await _handler.HandleAsync(command, CancellationToken);
        _mockValidator.Verify(x => x.ValidateAsync(command, CancellationToken), Times.Once);
    }

    [Fact]
    public async Task Handle_InvalidCommand_ThrowsValidationException()
    {
        // Arrange
        var command = new CreateOrderCommand();
        var validationResult = new ValidationResult(new[]
        {
            new ValidationFailure("CustomerId", "CustomerId is required")
        });

        _mockValidator.Setup(x => x.ValidateAsync(command, CancellationToken))
            .ReturnsAsync(validationResult);

        // Act & Assert
        await Assert.ThrowsAsync<ValidationException>(() => 
            _handler.HandleAsync(command, CancellationToken));
    }
}
```

## Integration Testing

### WebApplicationFactory Setup

```csharp
public class TestWebApplicationFactory<TStartup> : WebApplicationFactory<TStartup> where TStartup : class
{
    protected override void ConfigureWebHost(IWebHostBuilder builder)
    {
        builder.ConfigureAppConfiguration((context, config) =>
        {
            config.AddInMemoryCollection(new Dictionary<string, string?>
            {
                { "ConnectionStrings:DefaultConnection", "Data Source=:memory:" },
                { "Logging:LogLevel:Default", "Warning" }
            });
        });

        builder.ConfigureServices(services =>
        {
            // Remove real database
            var descriptor = services.SingleOrDefault(d => d.ServiceType == typeof(DbContextOptions<ApplicationDbContext>));
            if (descriptor != null) services.Remove(descriptor);

            // Add in-memory database
            services.AddDbContext<ApplicationDbContext>(options =>
                options.UseInMemoryDatabase("TestDb"));

            // Replace external services with mocks
            services.Replace(ServiceDescriptor.Scoped<IEmailService, MockEmailService>());
        });
    }
}
```

### Integration Test Example

```csharp
public class OrderIntegrationTests : IClassFixture<TestWebApplicationFactory<Program>>
{
    private readonly TestWebApplicationFactory<Program> _factory;
    private readonly HttpClient _client;

    public OrderIntegrationTests(TestWebApplicationFactory<Program> factory)
    {
        _factory = factory;
        _client = factory.CreateClient();
    }

    [Fact]
    public async Task CreateOrder_ValidRequest_ReturnsCreatedOrder()
    {
        // Arrange
        var request = new CreateOrderRequest
        {
            CustomerId = 1,
            Items = [new CreateOrderItemRequest { ProductId = 1, Quantity = 2, UnitPrice = 10.00m }]
        };

        var json = JsonSerializer.Serialize(request);
        var content = new StringContent(json, Encoding.UTF8, "application/json");

        // Act
        var response = await _client.PostAsync("/api/orders", content);

        // Assert
        response.StatusCode.Should().Be(HttpStatusCode.Created);
        
        var responseContent = await response.Content.ReadAsStringAsync();
        var order = JsonSerializer.Deserialize<OrderDto>(responseContent, new JsonSerializerOptions
        {
            PropertyNamingPolicy = JsonNamingPolicy.CamelCase
        });

        order.Should().NotBeNull();
        order!.CustomerId.Should().Be(1);
        order.TotalAmount.Should().Be(20.00m);
    }

    [Fact]
    public async Task CreateOrder_InvalidRequest_ReturnsBadRequest()
    {
        // Arrange
        var request = new CreateOrderRequest { CustomerId = 0 }; // Invalid

        var json = JsonSerializer.Serialize(request);
        var content = new StringContent(json, Encoding.UTF8, "application/json");

        // Act
        var response = await _client.PostAsync("/api/orders", content);

        // Assert
        response.StatusCode.Should().Be(HttpStatusCode.BadRequest);
    }
}
```

### Testing with Real Dependencies

```csharp
public class DatabaseIntegrationTests : IAsyncLifetime
{
    private readonly PostgreSqlContainer _dbContainer;
    private ApplicationDbContext _dbContext = null!;

    public DatabaseIntegrationTests()
    {
        _dbContainer = new PostgreSqlBuilder()
            .WithImage("postgres:15")
            .WithDatabase("testdb")
            .WithUsername("testuser")
            .WithPassword("testpass")
            .Build();
    }

    public async Task InitializeAsync()
    {
        await _dbContainer.StartAsync();

        var options = new DbContextOptionsBuilder<ApplicationDbContext>()
            .UseNpgsql(_dbContainer.GetConnectionString())
            .Options;

        _dbContext = new ApplicationDbContext(options);
        await _dbContext.Database.MigrateAsync();
    }

    public async Task DisposeAsync()
    {
        await _dbContext.DisposeAsync();
        await _dbContainer.DisposeAsync();
    }

    [Fact]
    public async Task CreateOrder_WithDatabase_PersistsCorrectly()
    {
        // Arrange
        var repository = new OrderRepository(_dbContext);
        var handler = new CreateOrderCommandHandler(repository, new OrderMapper());
        
        var command = new CreateOrderCommand
        {
            CustomerId = 1,
            Items = [new OrderItem { ProductId = 1, Quantity = 1, UnitPrice = 10.00m }]
        };

        // Act
        var result = await handler.HandleAsync(command, CancellationToken.None);

        // Assert
        result.Should().NotBeNull();
        result.Id.Should().BeGreaterThan(0);

        var savedOrder = await _dbContext.Orders.FindAsync(result.Id);
        savedOrder.Should().NotBeNull();
        savedOrder!.CustomerId.Should().Be(1);
    }
}
```

## Performance Testing

### Benchmark Tests

```csharp
[MemoryDiagnoser]
[SimpleJob(RuntimeMoniker.Net80)]
public class HandlerBenchmarks
{
    private IServiceProvider _serviceProvider = null!;
    private IMediator _mediator = null!;

    [GlobalSetup]
    public void Setup()
    {
        var services = new ServiceCollection();
        services.AddArcanicMediator()
            .AddCommands(Assembly.GetExecutingAssembly());
        
        // Add mock dependencies
        services.AddSingleton<IOrderRepository, MockOrderRepository>();
        
        _serviceProvider = services.BuildServiceProvider();
        _mediator = _serviceProvider.GetRequiredService<IMediator>();
    }

    [Benchmark]
    public async Task<OrderDto> CreateOrder()
    {
        var command = new CreateOrderCommand
        {
            CustomerId = 1,
            Items = [new OrderItem { ProductId = 1, Quantity = 1, UnitPrice = 10.00m }]
        };

        return await _mediator.Send(command);
    }

    [Benchmark]
    public async Task<PagedResult<OrderDto>> GetOrders()
    {
        var query = new GetOrdersByCustomerQuery { CustomerId = 1, Page = 1, PageSize = 10 };
        return await _mediator.Send(query);
    }
}
```

### Load Testing

```csharp
public class LoadTests : IClassFixture<TestWebApplicationFactory<Program>>
{
    private readonly TestWebApplicationFactory<Program> _factory;

    public LoadTests(TestWebApplicationFactory<Program> factory)
    {
        _factory = factory;
    }

    [Fact]
    public async Task CreateOrder_ConcurrentRequests_HandlesProperly()
    {
        // Arrange
        var clients = Enumerable.Range(0, 10)
            .Select(_ => _factory.CreateClient())
            .ToArray();

        var tasks = clients.Select(async client =>
        {
            var request = new CreateOrderRequest
            {
                CustomerId = Random.Shared.Next(1, 100),
                Items = [new CreateOrderItemRequest { ProductId = 1, Quantity = 1, UnitPrice = 10.00m }]
            };

            var json = JsonSerializer.Serialize(request);
            var content = new StringContent(json, Encoding.UTF8, "application/json");

            var stopwatch = Stopwatch.StartNew();
            var response = await client.PostAsync("/api/orders", content);
            stopwatch.Stop();

            return new { Response = response, ElapsedMs = stopwatch.ElapsedMilliseconds };
        }).ToArray();

        // Act
        var results = await Task.WhenAll(tasks);

        // Assert
        results.Should().OnlyContain(r => r.Response.IsSuccessStatusCode);
        results.Select(r => r.ElapsedMs).Max().Should().BeLessThan(1000); // Max 1 second
        results.Select(r => r.ElapsedMs).Average().Should().BeLessThan(500); // Avg 500ms
    }
}
```

## Testing Patterns

### Builder Pattern for Test Data

```csharp
public class OrderBuilder
{
    private int _customerId = 1;
    private List<OrderItem> _items = [];
    private decimal _totalAmount;

    public OrderBuilder WithCustomer(int customerId)
    {
        _customerId = customerId;
        return this;
    }

    public OrderBuilder WithItem(int productId, int quantity, decimal unitPrice)
    {
        _items.Add(new OrderItem { ProductId = productId, Quantity = quantity, UnitPrice = unitPrice });
        _totalAmount += quantity * unitPrice;
        return this;
    }

    public CreateOrderCommand BuildCommand()
    {
        return new CreateOrderCommand
        {
            CustomerId = _customerId,
            Items = _items
        };
    }

    public Order BuildEntity()
    {
        return new Order
        {
            CustomerId = _customerId,
            Items = _items,
            TotalAmount = _totalAmount,
            CreatedAt = DateTime.UtcNow
        };
    }
}

// Usage
var command = new OrderBuilder()
    .WithCustomer(123)
    .WithItem(productId: 1, quantity: 2, unitPrice: 15.99m)
    .WithItem(productId: 2, quantity: 1, unitPrice: 25.50m)
    .BuildCommand();
```

### Test Helpers

```csharp
public static class TestHelpers
{
    public static Mock<IDbSet<T>> CreateMockDbSet<T>(List<T> data) where T : class
    {
        var queryable = data.AsQueryable();
        var mockDbSet = new Mock<IDbSet<T>>();
        
        mockDbSet.As<IQueryable<T>>().Setup(m => m.Provider).Returns(queryable.Provider);
        mockDbSet.As<IQueryable<T>>().Setup(m => m.Expression).Returns(queryable.Expression);
        mockDbSet.As<IQueryable<T>>().Setup(m => m.ElementType).Returns(queryable.ElementType);
        mockDbSet.As<IQueryable<T>>().Setup(m => m.GetEnumerator()).Returns(queryable.GetEnumerator());
        
        return mockDbSet;
    }

    public static void VerifyAuditLog<T>(Mock<IAuditService> mockAuditService, string expectedType)
    {
        mockAuditService.Verify(x => x.LogAsync(
            It.Is<AuditEntry>(entry => entry.EventType == expectedType),
            It.IsAny<CancellationToken>()), Times.Once);
    }

    public static void SetupCurrentUser(Mock<ICurrentUser> mockCurrentUser, int userId, string userName = "TestUser", bool isAdmin = false)
    {
        mockCurrentUser.Setup(x => x.UserId).Returns(userId);
        mockCurrentUser.Setup(x => x.UserName).Returns(userName);
        mockCurrentUser.Setup(x => x.IsAuthenticated).Returns(true);
        mockCurrentUser.Setup(x => x.IsAdmin).Returns(isAdmin);
    }
}
```

## Best Practices

### 1. **Test Structure - AAA Pattern**

```csharp
[Fact]
public async Task MethodName_Scenario_ExpectedBehavior()
{
    // Arrange - Set up test data and mocks
    var command = new CreateOrderCommand { /* test data */ };
    _mockRepository.Setup(/* mock behavior */);

    // Act - Execute the method under test
    var result = await _handler.HandleAsync(command, CancellationToken);

    // Assert - Verify the outcome
    result.Should().NotBeNull();
    _mockRepository.Verify(/* verify interactions */, Times.Once);
}
```

### 2. **Use Meaningful Test Names**

```csharp
// ✅ Good - Descriptive
[Fact]
public async Task CreateOrder_WithValidData_ReturnsOrderWithCorrectTotal() { }

[Fact]
public async Task CreateOrder_WithEmptyItems_ThrowsValidationException() { }

// ❌ Bad - Generic
[Fact]
public async Task TestCreateOrder() { }

[Fact]
public async Task CreateOrder_Test1() { }
```

### 3. **Test Edge Cases**

```csharp
public class CreateOrderCommandHandlerTests
{
    [Theory]
    [InlineData(0)]     // Zero quantity
    [InlineData(-1)]    // Negative quantity
    public async Task CreateOrder_InvalidQuantity_ThrowsValidationException(int quantity)
    {
        var command = new CreateOrderCommand
        {
            CustomerId = 1,
            Items = [new OrderItem { ProductId = 1, Quantity = quantity, UnitPrice = 10.00m }]
        };

        await Assert.ThrowsAsync<ValidationException>(() => 
            _handler.HandleAsync(command, CancellationToken));
    }

    [Fact]
    public async Task CreateOrder_CustomerNotFound_ThrowsNotFoundException() { }

    [Fact]
    public async Task CreateOrder_ProductOutOfStock_ThrowsBusinessException() { }
}
```

### 4. **Mock External Dependencies Only**

```csharp
// ✅ Good - Mock external services
Mock<IEmailService> mockEmailService;
Mock<IPaymentGateway> mockPaymentGateway;
Mock<IHttpClient> mockHttpClient;

// ✅ Good - Use real objects for value objects/DTOs
var orderDto = new OrderDto { Id = 1, CustomerId = 1 };
var validationResult = new ValidationResult();

// ❌ Avoid - Don't mock what you own
// Mock<OrderDto> mockOrderDto;
// Mock<ValidationResult> mockValidationResult;
```

### 5. **Verify Behavior, Not Implementation**

```csharp
// ✅ Good - Test behavior
[Fact]
public async Task CreateOrder_ValidData_SendsConfirmationEmail()
{
    // Act
    await _handler.HandleAsync(command, CancellationToken);

    // Assert - Verify the behavior (email sent)
    _mockEmailService.Verify(x => x.SendAsync(
        It.Is<Email>(e => e.Subject.Contains("Order Confirmation")),
        CancellationToken), Times.Once);
}

// ❌ Bad - Test implementation details
[Fact]
public async Task CreateOrder_ValidData_CallsRepositoryAddMethod()
{
    // Don't test that specific methods are called
    // Test that the expected outcome occurs
}
```

### 6. **Use Test Categories**

```csharp
[Trait("Category", "Unit")]
public class CreateOrderCommandHandlerTests { }

[Trait("Category", "Integration")]
public class OrderIntegrationTests { }

[Trait("Category", "Performance")]
public class HandlerBenchmarks { }
```

### 7. **Keep Tests Fast and Independent**

```csharp
// ✅ Good - Fast, isolated test
[Fact]
public async Task CreateOrder_ValidData_ReturnsOrder()
{
    // Use mocks, no I/O operations
    // Test completes in milliseconds
}

// ❌ Slow - Avoid in unit tests
[Fact]
public async Task CreateOrder_ValidData_PersistsToDatabase()
{
    // Database I/O - belongs in integration tests
}
```

---

## Next Steps

- **[Command Module](https://github.com/arcanic-kit/Mediator/wiki/Command-Module)** - Command testing specifics
- **[Query Module](https://github.com/arcanic-kit/Mediator/wiki/Query-Module)** - Query testing patterns  
- **[Event Module](https://github.com/arcanic-kit/Mediator/wiki/Event-Module)** - Event testing strategies
- **[Pipeline Behaviors](https://github.com/arcanic-kit/Mediator/wiki/Pipeline-Behaviors)** - Pipeline testing

## Related Documentation

- **[Getting Started](https://github.com/arcanic-kit/Mediator/wiki/Getting-Started)** - Basic setup
- **[Pre and Post Handlers](https://github.com/arcanic-kit/Mediator/wiki/Pre-and-Post-Handlers)** - Handler testing
- **[Sample Projects](https://github.com/arcanic-kit/Mediator/tree/main/samples)** - Complete examples