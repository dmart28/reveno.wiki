# Reveno serialization

From the previous sections you know about [сommands](http://reveno.org/commands) and [transaction actions](http://reveno.org/transaction-actions), which are passed to appropriate handlers during transaction processing workflow. After that, the Reveno should somehow persist executed actions and also send commands to slave nodes, if it's used in clustering environment.

That's where serialization is needed. By default, we support two serializers out-of-the-box: [Protostuff](http://www.protostuff.io/) and [Default Java](http://docs.oracle.com/javase/7/docs/api/java/io/Serializable.html) .

Every serializer in the system must implement [TransactionInfoSerializer](//javadoc.reveno.org/org/reveno/atp/core/api/serialization/TransactionInfoSerializer.html) interface. It is used by an engine in a [chain](//javadoc.reveno.org/org/reveno/atp/core/engine/components/SerializersChain.html): protostuff is first in chain, as it's the fastest, and in case it fails, Java's default catches up. If it also fails, transaction is considered aborted.

You can always register your own chain of serializers:

```
reveno.domain().serializeWith(Arrays.asList(serializer1, serializer2));
```

Please note, that the registration of custom serializers **must happen** before an engine starts up, otherwise you will need to call `TransactionInfoSerializer#registerTransactionType(Class txDataType)` for every entity class by yourself.
