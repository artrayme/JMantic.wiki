## Main project concepts

The entire implementation is based on the ScMemory interface, which describes the general contract between the java code
and the sc-machine. This interface contains the methods that the sc-machine must have in order to work.

The sc-machine operates with sc-elements. The project has a hierarchy of interfaces that describes the types of
sc-elements and the relationships between sc-elements. At the top of this hierarchy is the sc-element itself, which is
represented by the scElement interface. There are 3 types of scElement:

* ScNode
* ScEdge
* ScLink

However, working directly with ScMemory can be not very convenient and efficient. The solution to this problem are
ScContexts. ScContext - a wrapper over ScMemory, which can provide a more convenient or faster interface for working
with ScMemory. At this moment, there is no unified ScContext interface in the project, but there are some
implementations of this idea.