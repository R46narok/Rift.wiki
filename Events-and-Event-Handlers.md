## Events and Event Handlers
 
An event, in a computing context, is an action or occurrence that can be identified by a program and has significance for system hardware or software. Events can be user-generated, such as keystrokes and mouse clicks, or system-generated, such as program loading, running out of memory and errors.

In a microservice context, events are a way for asynchronous communication via a service bus. *Rift* handles events in a Pub/Sub fashion.

## Examples

To subscribe to an event, first create an event data model.
```c#
// UserCreatedEvent.cs
public class UserCreatedEvent : DomainEvent
{
    public string Id { get; set; }
    public string UserName { get; set; }
}
```

Then create a handler, which will execute every time an event is received. 
```c#
// UserCreatedEventHandler.cs
[DomainEventHandlerConfiguration("TOPIC_NAME", "SUBSCRIPTION_NAME")]
public class UserCreatedEventHandler : IDomainEventHandler<UserCreatedEvent>
{
    private readonly IServiceProvider _provider;

    // Supports dependency injection
    public UserCreatedEventHandler(IServiceProvider provider)
    {
        _provider = provider;
    }
    
    public async Task HandleAsync(UserCreatedEvent domainEvent, CancellationToken cancellationToken = default)
    {
        // A scope MUST be created, because
        // EventHandlers are registered as Singletons, but DbContexts and Repositories are scoped(Scoped or Transient)
        // Singletons > Scoped
        using var scope = _provider.CreateScope();
        
        // Proceed with handling the data
        // ...
    }
}
```