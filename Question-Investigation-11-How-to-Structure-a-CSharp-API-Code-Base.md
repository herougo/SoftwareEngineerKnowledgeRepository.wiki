## Questions

1) How do you organize your code in a C# API code base?
2) When writing code in python, you generally structure your code by writing a writing a function, which calls helper functions, which may call other helper functions and so on. How does this translate into C#'s way of doing things (e.g. using dependency injection, individual services, and command handlers, etc)?

## Response

There are 2 approaches that I found.

1) Mediatr / CQRS
2) Pure services

### Simple CreateOrder Example

Consider the following operation.
```
Create Order
1) Create a base order and save it to the database.
2) Call MakePayment (part of the payment module, which calls a payment processor and saves the result to a database) and receive a payment ID and result
3) Update and save the order to the DB with the appropriate status.
```

Approaches

1) **Pure Service**: ChatGPT wrote a CreateOrderService class, which uses a ProcessPaymentService class.
2) **Mediatr Command Handler**: ChatGPT wrote a CreateOrderCommandHandler class, which uses Mediatr to send a MakePaymentCommand. 

See the [Appendix](https://github.com/herougo/SoftwareEngineerKnowledgeRepository/wiki/Question-Investigation-11-How-to-Structure-a-CSharp-API-Code-Base#Appendix) for code

### Where should helper functions of core functionality go?

Consider the following options.

(Situation -> Recommended Approach)

1) Business rule shared -> Extract dedicated service (e.g. OrderPricingService)
2) Order behavior -> Move into Order entity (e.g. ApplyPaymentResult)
3) Pure computation -> Static helper
4) Migration / time-boxed -> Temporary shared service (e.g. SharedOrderService)
5) “We don’t know yet” -> Extract smallest meaningful service

If your in a time-boxed situation, you can put it in a SharedOrderService, with the intention of splitting it up into smaller services later (separation of concerns).

## Appendix

### Appendix: Pure Service Approach

```csharp
public class CreateOrderService : ICreateOrderService
{
    private readonly IOrderRepository _orderRepository;
    private readonly IPaymentService _paymentService;

    public CreateOrderService(
        IOrderRepository orderRepository,
        IPaymentService paymentService)
    {
        _orderRepository = orderRepository;
        _paymentService = paymentService;
    }

    public async Task<Guid> CreateOrderAsync(decimal amount, CancellationToken ct)
    {
        // 1. Create base order
        var order = new Order
        {
            Id = Guid.NewGuid(),
            Amount = amount,
            Status = OrderStatus.PendingPayment
        };

        await _orderRepository.AddAsync(order, ct);

        // 2. Make payment
        var paymentResult = await _paymentService.MakePaymentAsync(
            order.Id,
            order.Amount,
            ct);

        // 3. Update order status
        order.PaymentId = paymentResult.PaymentId;
        order.Status = paymentResult.Success
            ? OrderStatus.Paid
            : OrderStatus.PaymentFailed;

        await _orderRepository.UpdateAsync(order, ct);

        return order.Id;
    }
}
```

### Appendix: Mediatr Command Handler approach

```csharp
public sealed class CreateOrderCommandHandler
    : IRequestHandler<CreateOrderCommand, Guid>
{
    private readonly IOrderRepository _orderRepository;
    private readonly IMediator _mediator;
    private readonly IUnitOfWork _uow;

    public CreateOrderCommandHandler(
        IOrderRepository orderRepository,
        IMediator mediator,
        IUnitOfWork uow)
    {
        _orderRepository = orderRepository;
        _mediator = mediator;
        _uow = uow;
    }

    public async Task<Guid> Handle(
        CreateOrderCommand request,
        CancellationToken ct)
    {
        // 1️⃣ Create base order
        var order = Order.Create(
            request.CustomerId,
            request.Amount
        );

        _orderRepository.Add(order);
        await _uow.SaveChangesAsync(ct);

        // 2️⃣ Make payment
        var paymentResult = await _mediator.Send(
            new MakePaymentCommand(order.Id, order.Amount),
            ct
        );

        // 3️⃣ Update order status
        if (paymentResult.IsSuccessful)
        {
            order.MarkPaid(paymentResult.PaymentId);
        }
        else
        {
            order.MarkPaymentFailed(paymentResult.FailureReason);
        }

        await _uow.SaveChangesAsync(ct);

        return order.Id;
    }
}
```
