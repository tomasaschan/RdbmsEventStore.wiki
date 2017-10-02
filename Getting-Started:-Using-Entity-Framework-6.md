Most of the work is already done for you, but there are a few things you'll have to do yourself in order to use RdbmsEventStore with Entity Framework 6.

## Create an `IEvent` implementation for your data model

There is a default implementation as `Event<TId>` in the library, but since EF6 doesn't support generic entity types, you must create a non-generic subclass for it:

    public class YourEventType : Event<Guid> { } // or Event<long>, or whatever ID type you want

If you want to add metadata, such as the user id of the user who triggered the event, this is where you do that.

## Create a `DbContext` implementation with a `DbSet<YourEventType`

This can also inherit directly from the built-in `EventStoreContext<TEvent>`:

    public class YourEventStoreContext : EventStoreContext<YourEventType>
    {
        public YourEventStoreContext() : base("name=NameOfYourConnectionString") { }
    }

The constructor parameter is just passed along to the underlying `DbContext`. You can of course add other constructors if you need it for e.g. your design-time tooling; this variant at least works with EF Migrations.