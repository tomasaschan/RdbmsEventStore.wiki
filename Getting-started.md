The RdbmsEventStore has a few common components, and a few components specific to the backing database engine.

## The Event Registry

In order to keep track of your event types, and to handle serialization and deserialization of event payloads, you must build an _event registry_ for your events. In its simplest form, it is just a bi-directional dictionary between `string`s (event names) and `System.Type`s (event types). In most common use cases, you can use an `AssemblyEventRegistry`, that does a lot of the work for you:

    var eventRegistry = new AssemblyEventRegistry(
        typeof(SomeEventType),
        type => type.Name.EndsWith("Event"));

The predicate is optional, and only types for which it returns `true` are added to the registry.

## The Event Factory

RdbmsEventStore is extensible, so that you can create your own event type and add whatever metadata you need. Therefore, the implementation depends on having an _event factory_ available, which will take your event payloads, serialize them, add metadata and return an instance of the event type you'll persist. In most cases, though, you'll be fine with an event type that's just a plain implementation of the `IEvent<TId>` interface (the generic type parameter is the type of the event and stream ids), and for that case the default event factory will be enough:

    var eventFactory = new DefaultEventFactory(eventRegistry);

Since the event factory is responsible for the serialization, this is the class you override if you want to use a different serialization scheme.

## The Write Lock

In order to ensure that you don't have multiple threads adding events simultaneously, your event store should depend on the _write lock_. There is an interface `IWriteLock` and a default implementation `WriteLock` that just wraps an `AsyncLock` from [Stephen Cleary's AsyncEx suite](https://github.com/StephenCleary/AsyncEx#asynclock):

    var writeLock = new WriteLock();

## Event Types

There are two "levels" of event types in RdbmsEventStore: one of them are your own POCO events, that require no ceremony or special interfaces other than the possibility to serialize and deserialize them. The other is the wrapping implementation of `IEvent`, which carries metadata such as `EventId` and `StreamId` as well as the serialized payload from your POCO event.

This is where it gets interesting, but also where we have to split up based on the backing data storage you'll be using.

## Choosing a backing data store

Currently, only EF6 is implemented, but there are plans for at least EF Core and SQL Server without EF as well.

[[Getting Started: Using Entity Framework 6]]