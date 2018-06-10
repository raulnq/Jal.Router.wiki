# Using Azure Service Bus
Create a console app and install these packages
* [Jal.Router](https://www.nuget.org/packages/Jal.Router/)
* [Jal.Router.AzureServiceBus](https://www.nuget.org/packages/Jal.Router.AzureServiceBus/)

Create the message and the message handler class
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
Setup the queue listener 
```
public class RouterConfigurationSource : AbstractRouterConfigurationSource
{
    public RouterConfigurationSource()
    {
	RegisterHandler<IMessageHandler>("handler")
	.ToListenPointToPointChannel<AppSettingValueSettingFinder>("queuename", x => "servicebusendpoint")
	.ForMessage<Message>().Using<MessageHandler>(x =>
	{
		x.With((request, handler) => handler.Handle(request));
	});               
    }
}
```
# Using LightInject as IoC container
Install these packages
* [Jal.Router.LightInject.Installer](https://www.nuget.org/packages/Jal.Router.LightInject.Installer/)
* [Jal.Router.AzureServiceBus.LightInject.Installer](https://www.nuget.org/packages/Jal.Router.AzureServiceBus.LightInject.Installer/)
* [Jal.Locator.LightInject](https://www.nuget.org/packages/Jal.Locator.LightInject/)

Setup the host 
```
var container = new ServiceContainer();
container.RegisterRouter(new IRouterConfigurationSource[] { new RouterConfigurationSource() });
container.RegisterFrom<ServiceLocatorCompositionRoot>();
container.RegisterAzureServiceBusRouter();
container.Register<IMessageHandler, MessageHandler>(typeof(MessageHandler).FullName, new PerContainerLifetime());
var host = container.GetInstance<IHost>();
host.Configuration.UsingAzureServiceBus();
host.RunAndBlock();  
```
# Using Castle Windsor as IoC container
Install these packages