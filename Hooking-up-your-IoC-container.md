Hooking up your IoC container will of course look different depending on both which container you use, and which storage backend you use. Here's an example using [Autofac](https://github.com/autofac/autofac) and EF6:

    public class EventSourcingModule : Module
    {
        protected override void Load(ContainerBuilder builder)
        {
            // If we don't say anything else, use any class from the RdbmsEventStore library as a singleton
            // Note that this includes the WriteLock, which absolutely *mustÄ be singleton
            builder.RegisterAssemblyTypes(typeof(IEventStore<,,>).GetTypeInfo().Assembly)
                .AsImplementedInterfaces()
                .SingleInstance();

            // We have to build the event registry ourselves
            builder.RegisterInstance(new TranslatingEventRegistry(
                new Dictionary<string, string>
                {
                    // If events are renamed (e.g. if switching from SimpleEventRegistry to AssemblyEventRegistry)
                    // add translations here. Example:
                    { "OldEventName", "NewEventName" }
                },
                new AssemblyEventRegistry(typeof(MessagePostedEvent), type => type.Name.EndsWith("Event"))))
                .AsImplementedInterfaces()
                .SingleInstance();

            // We also have to register the event factory ourselves
            // since we need to choose its generic type arguments
            builder
                .RegisterType<EventFactory<Guid, long, Event>>()
                .AsImplementedInterfaces()
                .SingleInstance();

            // The db context needs to be scoped, since it is not thread-safe
            builder
                .RegisterType<EventsContext>()
                .AsSelf()
                .AsImplementedInterfaces()
                .InstancePerLifetimeScope();

            // Therefore, the event store also needs to be scoped
            builder
                .RegisterType<EntityFrameworkEventStore<long, EventsContext, Event>>()
                .AsImplementedInterfaces()
                .InstancePerLifetimeScope();
        }
    }