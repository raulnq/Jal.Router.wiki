# Run the host (LightInject and Azure Sevice Bus)
```
    var container = new ServiceContainer();
    container.RegisterRouter(new IRouterConfigurationSource[] {});
    container.RegisterFrom<ServiceLocatorCompositionRoot>();
    container.RegisterAzureServiceBusRouter();
    var host = container.GetInstance<IHost>();
    host.Configuration.UsingAzureServiceBus();
    host.Run();
```
# Listen
Step 1: Create the message and the message handler class
```
public class Message
{
    public string Text { get; set; }
}

public interface IMessageHandler
{
    void Handle(Message message);
}

public class MessageHandler : IMessageHandler
{
    public void Handle(Message message)
    {
        Console.WriteLine("Hello world!!");
    }
}
```
Step 2: Setup the listener
```
public class RouterConfigurationSource : AbstractRouterConfigurationSource
{
    public RouterConfigurationSource()
    {
	RegisterHandler<IMessageHandler>("handler")
	.ToListenQueue<IMessageHandler, AppSettingValueSettingFinder>("queuename", x => "servicebusendpoint")
	.ForMessage<Message>().Using<MessageHandler>(x =>
	{
		x.With((request, handler) => handler.Handle(request));
	});               
    }
}
```
Step 3: Update the host
```
            var container = new ServiceContainer();
            container.RegisterRouter(new IRouterConfigurationSource[] { new RouterConfigurationSource() });
            container.RegisterFrom<ServiceLocatorCompositionRoot>();
            container.RegisterAzureServiceBusRouter();

            container.Register<IMessageHandler, MessageHandler>(typeof(MessageHandler).FullName, new PerContainerLifetime());

            var host = container.GetInstance<IHost>();
            host.Configuration.UsingAzureServiceBus();
            host.Run();  
```