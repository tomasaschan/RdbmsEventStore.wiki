As with EF6, most of the work is already done for you, but you'll need to create specializations of a few types to indicate to RdbmsEventStore what behavior you want.

### Create an IPersistedEvent implementation for your data model

In addition to the `IEvent<TStreamId>` interface and its default implementation `Event<TStreamId>`, which had a `Type` and an `object` representing your event payload, you also need an implementation of `IPersistedEvent<TId, TStreamId>`, which instead has a `string` and a `byte[]`, representing the serialized payload. The generic type parameter `TId` in `IPersistedEvent<TId, TStreamId>` indicates the primary key type in the table where you'll store your events.

There is a default implementation `EFCoreEvent<TId, TStreamId>` in the library, but since EF Core doesn't support generic entity types, you must create a non-generic subclass for it:

    public class YourPersistedEvent : EFCoreEvent<Guid, string> { } // or EFCoreEvent<long, long>, etc

The id types can be the same or not, it's entirely up to you. If you want to add metadata, such as the user id of the user who triggered the event, you can include that in `YourPersistedEvent` too.