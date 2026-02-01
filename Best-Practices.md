Essential best practices for building robust applications with Arcanic Mediator.

## Table of Contents

- [General Principles](#general-principles)
- [Command Best Practices](#command-best-practices)
- [Query Best Practices](#query-best-practices)
- [Event Best Practices](#event-best-practices)
- [Handler Design](#handler-design)
- [Testing Guidelines](#testing-guidelines)
- [Performance Tips](#performance-tips)
- [Error Handling](#error-handling)

## General Principles

### 1. **Single Responsibility Principle**
Each handler should have one clear responsibility.

```csharp
// ✅ Good - Focused responsibility
public class CreateOrderCommandHandler : ICommandHandler<CreateOrderCommand, OrderDto>
{
    // Only handles order creation
}

// ❌ Bad - Multiple responsibilities
public class OrderManagementHandler : ICommandHandler<CreateOrderCommand, OrderDto>
{
    // Handles creation, updates, deletions, notifications, etc.
}
```

### 2. **Keep Messages Simple and Immutable**

```csharp
// ✅ Good - Simple, focused, immutable
public class CreateOrderCommand : ICommand<OrderDto>
{
    public int CustomerId { get; init; }
    public IReadOnlyList<OrderItem> Items { get; init; } = [];
    public string? Notes { get; init; }
}

// ❌ Bad - Complex, mutable
public class OrderCommand : ICommand<object>
{
    public int? CustomerId { get; set; }
    public List<object> Items { get; set; } = [];
    public Dictionary<string, object> Metadata { get; set; } = [];
    public Action<object>? Callback { get; set; }
}
```

### 3. **Use Meaningful Names**

```csharp
// ✅ Good - Clear intent
public class CreateCustomerOrderCommand : ICommand<OrderDto> { }
public class GetActiveProductsByCategoryQuery : IQuery<IEnumerable<ProductDto>> { }
public class OrderPaymentProcessedEvent : IEvent { }

// ❌ Bad - Generic names
public class OrderCommand : ICommand<object> { }
public class DataQuery : IQuery<object> { }
public class UpdateEvent : IEvent { }
```

## Command Best Practices

### 1. **Commands Should Represent Business Intent**

```csharp
// ✅ Good - Business-focused
public class PlaceOrderCommand : ICommand<OrderConfirmation>
public class PromoteCustomerToVipCommand : ICommand
public class ProcessRefundCommand : ICommand<RefundResult>

// ❌ Bad - Data-focused
public class UpdateOrderStatusCommand : ICommand
public class InsertCustomerCommand : ICommand
public class DeleteRecordCommand : ICommand
```

### 2. **Include All Necessary Data**

```csharp
// ✅ Good - Self-contained
public class CreateProductCommand : ICommand<ProductDto>
{
    public string Name { get; init; } = string.Empty;
    public string Description { get; init; } = string.Empty;
    public decimal Price { get; init; }
    public int CategoryId { get; init; }
    public string Sku { get; init; } = string.Empty;
    public bool IsActive { get; init; } = true;
}

// ❌ Bad - Requires additional lookups
public class CreateProductCommand : ICommand<ProductDto>
{
    public string Name { get; init; } = string.Empty;
    // Missing essential data - handler will need to look up defaults
}
```

### 3. **Validate Early and Fail Fast**

```csharp
public class CreateOrderCommandHandler : ICommandHandler<CreateOrderCommand, OrderDto>
{
    public async Task<OrderDto> HandleAsync(CreateOrderCommand request, CancellationToken cancellationToken = default)
    {
        // ✅ Validate immediately
        if (request.CustomerId <= 0)
            throw new ArgumentException("Customer ID is required", nameof(request.CustomerId));
        
        if (!request.Items.Any())
            throw new ArgumentException("Order must contain at least one item", nameof(request.Items));

        // Continue with business logic...
    }
}
```

## Query Best Practices

### 1. **Design for Specific Use Cases**

```csharp
// ✅ Good - Specific queries
public class GetCustomerOrderHistoryQuery : IQuery<IEnumerable<OrderSummaryDto>>
{
    public int CustomerId { get; init; }
    public int MaxResults { get; init; } = 50;
    public DateTime? Since { get; init; }
}

public class GetProductsForCategoryPageQuery : IQuery<PagedResult<ProductDto>>
{
    public int CategoryId { get; init; }
    public int Page { get; init; } = 1;
    public int PageSize { get; init; } = 20;
    public ProductSortOrder SortOrder { get; init; } = ProductSortOrder.Name;
}

// ❌ Bad - Generic query
public class GetDataQuery : IQuery<object>
{
    public string Entity { get; set; } = string.Empty;
    public Dictionary<string, object> Filters { get; set; } = [];
}
```

### 2. **Implement Proper Pagination**

```csharp
// ✅ Good - Proper pagination
public class GetOrdersQuery : IQuery<PagedResult<OrderDto>>
{
    public int Page { get; init; } = 1;
    public int PageSize { get; init; } = 25;
    
    public bool IsValidPageSize => PageSize is > 0 and <= 100;
}

public class PagedResult<T>
{
    public IEnumerable<T> Items { get; init; } = [];
    public int TotalCount { get; init; }
    public int Page { get; init; }
    public int PageSize { get; init; }
    public int TotalPages => (int)Math.Ceiling((double)TotalCount / PageSize);
    public bool HasNextPage => Page < TotalPages;
    public bool HasPreviousPage => Page > 1;
}
```

### 3. **Use Appropriate Return Types**

```csharp
// ✅ Good - Specific DTOs
public class GetUserQuery : IQuery<UserDto>
public class SearchProductsQuery : IQuery<IEnumerable<ProductDto>>
public class GetDashboardStatsQuery : IQuery<DashboardStatsDto>

// ✅ Good - Nullable for optional data
public class GetUserByEmailQuery : IQuery<UserDto?>

// ❌ Bad - Generic returns
public class GetStuffQuery : IQuery<object>
public class RetrieveDataQuery : IQuery<dynamic>
```

## Event Best Practices

### 1. **Name Events in Past Tense**

```csharp
// ✅ Good - Past tense, descriptive
public class OrderPlacedEvent : IEvent
public class CustomerRegisteredEvent : IEvent  
public class ProductPriceChangedEvent : IEvent
public class PaymentProcessedEvent : IEvent

// ❌ Bad - Present tense or unclear
public class OrderEvent : IEvent
public class PlaceOrderEvent : IEvent
public class ProcessPayment : IEvent
```

### 2. **Make Events Self-Contained**

```csharp
// ✅ Good - Contains all relevant information
public class OrderShippedEvent : IEvent
{
    public int OrderId { get; init; }
    public int CustomerId { get; init; }
    public string CustomerEmail { get; init; } = string.Empty;
    public string TrackingNumber { get; init; } = string.Empty;
    public string ShippingCarrier { get; init; } = string.Empty;
    public DateTime ShippedAt { get; init; } = DateTime.UtcNow;
    public IReadOnlyList<OrderItemDto> Items { get; init; } = [];
}

// ❌ Bad - Minimal information requiring lookups
public class OrderShippedEvent : IEvent
{
    public int OrderId { get; init; }
    // Handlers will need to fetch order, customer, and item details
}
```

### 3. **Handle Event Failures Gracefully**

```csharp
public class OrderShippedEmailHandler : IEventHandler<OrderShippedEvent>
{
    public async Task HandleAsync(OrderShippedEvent request, CancellationToken cancellationToken = default)
    {
        try
        {
            await _emailService.SendShippingNotificationAsync(request.CustomerEmail, cancellationToken);
        }
        catch (EmailServiceException ex)
        {
            // ✅ Log but don't throw - email failure shouldn't break order processing
            _logger.LogError(ex, "Failed to send shipping notification for order {OrderId}", request.OrderId);
            
            // ✅ Optionally queue for retry
            await _retryService.EnqueueEmailRetryAsync(request, cancellationToken);
        }
    }
}
```

## Handler Design

### 1. **Keep Handlers Thin**

```csharp
// ✅ Good - Delegates to domain services
public class CreateOrderCommandHandler : ICommandHandler<CreateOrderCommand, OrderDto>
{
    private readonly IOrderService _orderService;
    private readonly IMapper _mapper;

    public async Task<OrderDto> HandleAsync(CreateOrderCommand request, CancellationToken cancellationToken = default)
    {
        var order = await _orderService.CreateOrderAsync(request, cancellationToken);
        return _mapper.Map<OrderDto>(order);
    }
}

// ❌ Bad - Contains business logic
public class CreateOrderCommandHandler : ICommandHandler<CreateOrderCommand, OrderDto>
{
    public async Task<OrderDto> HandleAsync(CreateOrderCommand request, CancellationToken cancellationToken = default)
    {
        // Validation logic
        // Pricing calculations  
        // Inventory checks
        // Tax calculations
        // Database operations
        // Email sending
        // 50+ lines of business logic
    }
}
```

### 2. **Use Dependency Injection Properly**

```csharp
// ✅ Good - Clear dependencies
public class CreateOrderCommandHandler : ICommandHandler<CreateOrderCommand, OrderDto>
{
    private readonly IOrderRepository _orderRepository;
    private readonly ICustomerService _customerService;
    private readonly IInventoryService _inventoryService;
    private readonly IMapper _mapper;
    private readonly ILogger<CreateOrderCommandHandler> _logger;

    public CreateOrderCommandHandler(
        IOrderRepository orderRepository,
        ICustomerService customerService,
        IInventoryService inventoryService,
        IMapper mapper,
        ILogger<CreateOrderCommandHandler> logger)
    {
        _orderRepository = orderRepository ?? throw new ArgumentNullException(nameof(orderRepository));
        _customerService = customerService ?? throw new ArgumentNullException(nameof(customerService));
        _inventoryService = inventoryService ?? throw new ArgumentNullException(nameof(inventoryService));
        _mapper = mapper ?? throw new ArgumentNullException(nameof(mapper));
        _logger = logger ?? throw new ArgumentNullException(nameof(logger));
    }
}
```

### 3. **Use Pre/Post Handlers for Cross-Cutting Concerns**

```csharp
// ✅ Good - Separation of concerns
public class CreateOrderValidationPreHandler : ICommandPreHandler<CreateOrderCommand>
{
    // Only validation logic
}

public class CreateOrderAuthorizationPreHandler : ICommandPreHandler<CreateOrderCommand>
{
    // Only authorization logic
}

public class CreateOrderAuditPostHandler : ICommandPostHandler<CreateOrderCommand>
{
    // Only audit logging
}

public class CreateOrderCommandHandler : ICommandHandler<CreateOrderCommand, OrderDto>
{
    // Only core business logic
}
```

## Testing Guidelines

### 1. **Structure Tests with AAA Pattern**

```csharp
[Fact]
public async Task CreateOrder_ValidCommand_ReturnsOrderWithCorrectTotal()
{
    // Arrange
    var command = new CreateOrderCommand
    {
        CustomerId = 1,
        Items = [new OrderItem { ProductId = 1, Quantity = 2, UnitPrice = 10.00m }]
    };
    
    _mockRepository.Setup(x => x.SaveAsync(It.IsAny<Order>(), CancellationToken))
        .ReturnsAsync(new Order { Id = 123, TotalAmount = 20.00m });

    // Act
    var result = await _handler.HandleAsync(command, CancellationToken);

    // Assert
    result.Should().NotBeNull();
    result.Id.Should().Be(123);
    result.TotalAmount.Should().Be(20.00m);
}
```

### 2. **Test Behaviors, Not Implementation**

```csharp
// ✅ Good - Test behavior
[Fact]
public async Task CreateOrder_ValidCommand_SendsConfirmationEmail()
{
    // Arrange & Act
    await _handler.HandleAsync(command, CancellationToken);

    // Assert - Verify the behavior occurred
    _mockEmailService.Verify(x => x.SendConfirmationAsync(
        It.Is<string>(email => email == "customer@example.com"),
        It.IsAny<CancellationToken>()), Times.Once);
}

// ❌ Bad - Test implementation details
[Fact]
public async Task CreateOrder_ValidCommand_CallsRepositoryAddMethod()
{
    // Don't test which internal methods are called
}
```

### 3. **Use Builder Pattern for Complex Test Data**

```csharp
// ✅ Good - Readable test data creation
var command = new OrderBuilder()
    .ForCustomer(123)
    .WithItem(productId: 1, quantity: 2, price: 15.99m)
    .WithItem(productId: 2, quantity: 1, price: 25.50m)
    .WithShipping(ShippingMethod.Express)
    .BuildCommand();

// ✅ Good - Builder implementation
public class OrderBuilder
{
    private int _customerId = 1;
    private readonly List<OrderItem> _items = [];
    private ShippingMethod _shippingMethod = ShippingMethod.Standard;

    public OrderBuilder ForCustomer(int customerId)
    {
        _customerId = customerId;
        return this;
    }

    public OrderBuilder WithItem(int productId, int quantity, decimal price)
    {
        _items.Add(new OrderItem { ProductId = productId, Quantity = quantity, UnitPrice = price });
        return this;
    }

    public CreateOrderCommand BuildCommand() => new()
    {
        CustomerId = _customerId,
        Items = _items.AsReadOnly(),
        ShippingMethod = _shippingMethod
    };
}
```

## Performance Tips

### 1. **Use Async/Await Properly**

```csharp
// ✅ Good - Proper async usage
public async Task<OrderDto> HandleAsync(CreateOrderCommand request, CancellationToken cancellationToken = default)
{
    var customer = await _customerRepository.GetByIdAsync(request.CustomerId, cancellationToken);
    var products = await _productRepository.GetByIdsAsync(request.Items.Select(i => i.ProductId), cancellationToken);
    
    var order = _orderService.CreateOrder(customer, products, request.Items);
    var savedOrder = await _orderRepository.SaveAsync(order, cancellationToken);
    
    return _mapper.Map<OrderDto>(savedOrder);
}

// ❌ Bad - Blocking async calls
public async Task<OrderDto> HandleAsync(CreateOrderCommand request, CancellationToken cancellationToken = default)
{
    var customer = _customerRepository.GetByIdAsync(request.CustomerId, cancellationToken).Result;
    var products = _productRepository.GetByIdsAsync(request.Items.Select(i => i.ProductId), cancellationToken).GetAwaiter().GetResult();
}
```

### 2. **Implement Caching for Expensive Queries**

```csharp
// ✅ Good - Cacheable query
public class GetProductCatalogQuery : IQuery<IEnumerable<ProductDto>>, ICacheable
{
    public int CategoryId { get; init; }
    
    public string CacheKey => $"product_catalog_{CategoryId}";
    public TimeSpan CacheDuration => TimeSpan.FromMinutes(15);
}
```

### 3. **Use Pagination for Large Datasets**

```csharp
// ✅ Good - Always paginate large results
public class GetOrdersQuery : IQuery<PagedResult<OrderDto>>
{
    public int CustomerId { get; init; }
    public int Page { get; init; } = 1;
    public int PageSize { get; init; } = 25;
    
    // Enforce reasonable limits
    public int EffectivePageSize => Math.Min(PageSize, 100);
}
```

## Error Handling

### 1. **Use Domain-Specific Exceptions**

```csharp
// ✅ Good - Domain-specific exceptions
public class CustomerNotFoundException : NotFoundException
{
    public CustomerNotFoundException(int customerId) 
        : base($"Customer with ID {customerId} was not found") { }
}

public class InsufficientInventoryException : BusinessException
{
    public InsufficientInventoryException(int productId, int requested, int available)
        : base($"Insufficient inventory for product {productId}. Requested: {requested}, Available: {available}") { }
}

// ✅ Usage in handler
if (customer == null)
    throw new CustomerNotFoundException(request.CustomerId);

if (availableQuantity < requestedQuantity)
    throw new InsufficientInventoryException(productId, requestedQuantity, availableQuantity);
```

### 2. **Implement Proper Logging**

```csharp
public class CreateOrderCommandHandler : ICommandHandler<CreateOrderCommand, OrderDto>
{
    public async Task<OrderDto> HandleAsync(CreateOrderCommand request, CancellationToken cancellationToken = default)
    {
        using var scope = _logger.BeginScope("Creating order for customer {CustomerId}", request.CustomerId);
        
        try
        {
            _logger.LogInformation("Starting order creation for {ItemCount} items", request.Items.Count);
            
            var result = await ProcessOrderAsync(request, cancellationToken);
            
            _logger.LogInformation("Successfully created order {OrderId}", result.Id);
            return result;
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Failed to create order for customer {CustomerId}", request.CustomerId);
            throw;
        }
    }
}
```

### 3. **Handle Cancellation Properly**

```csharp
public async Task<OrderDto> HandleAsync(CreateOrderCommand request, CancellationToken cancellationToken = default)
{
    // ✅ Pass cancellation token through the call chain
    var customer = await _customerRepository.GetByIdAsync(request.CustomerId, cancellationToken);
    
    // ✅ Check for cancellation before expensive operations
    cancellationToken.ThrowIfCancellationRequested();
    
    var order = await _orderService.ProcessOrderAsync(request, cancellationToken);
    
    // ✅ Continue passing token
    return await _orderRepository.SaveAsync(order, cancellationToken);
}
```

---

## Quick Reference Checklist

### Commands ✅
- [ ] Named as imperative verbs (CreateOrder, UpdateUser)
- [ ] Include all necessary data
- [ ] Return appropriate result types
- [ ] Validate input early
- [ ] Handle business exceptions properly

### Queries ✅  
- [ ] Named as questions (GetUser, SearchProducts)
- [ ] Include pagination for large datasets
- [ ] Return specific DTOs
- [ ] Implement caching where appropriate
- [ ] Optimize for read performance

### Events ✅
- [ ] Named in past tense (OrderCreated, PaymentProcessed)
- [ ] Contain all relevant data
- [ ] Handlers fail gracefully
- [ ] Multiple handlers can process same event
- [ ] Immutable event data

### Handlers ✅
- [ ] Single responsibility
- [ ] Thin handlers, delegate to services
- [ ] Proper dependency injection
- [ ] Use pre/post handlers for cross-cutting concerns
- [ ] Include proper logging

### Testing ✅
- [ ] AAA pattern (Arrange, Act, Assert)
- [ ] Test behaviors, not implementation
- [ ] Use meaningful test names
- [ ] Mock external dependencies only
- [ ] Include edge case testing

