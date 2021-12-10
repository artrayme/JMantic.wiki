## How to use

First, you have to choose the ScMemory implementation you want to use. The simplest is the SyncScMemory implementation,
which is a websocket client that is not designed to work in a multithreading environment.

```java
ScMemory memory = new SyncOstisScMemory(new URI("ws://localhost:8090/ws_json"));
```

After creating a ScMemory, you can use it immediately, but you can wrap it in a ScContext. For this example we will take
UncheckedScContext because it helps us not to handle exceptions (this is a very bad practice, never do that. This
implementation is just an example)

```java
UncheckedScContext scContext = new UncheckedScContext(memory);
```

Now that we have the ScContext, we can do some actions on the ScMemory. For example, creating a node

```java
ScNode node=scContext.createNode(NodeType.NODE);
```

Or creating an edge between the nodes

```java
ScNode source=scContext.createNode(NodeType.NODE);
ScNode target=scContext.createNode(NodeType.NODE);
ScEdge edge=scContext.createEdge(EdgeType.ACCESS,source,target);
```
