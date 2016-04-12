## The [PersistenceAPI]() Explained

#### Introduction
In this tutorial you will learn how to:
* Save and Load your HTM.java Networks, or...
* Write and Read other HTM.java object separately, or...
* Convert (serialize) them to an intermittent data structure (byte array), or...
* CheckPoint them (quick snapshot while running) or... 
* Write/read them from an IOStream. (using the lower level api: SerializerCore.java)

The PersistenceAPI describes a set of methods you can use to read and write your HTM.java Networks to/from a file or IOStream. This code is specialized to handle the saving and loading of HTM.java Network API objects (such as, well yes... Networks... and Regions, Layers, Connections, Parameters etc.). Almost all HTM.java objects are [Persistable]() (subclass of Serializable which offers pre and post operations to ease setup).

***
#### So... what is it? ...and how do I use it? 

The PersistenceAPI is an object you get back from a static factory method on Persistence like this:
```Java
PersistenceAPI api = Persistence.get();
```
or
```Java
SerialConfig config = new SerialConfig(); // See constructors & class for defaults to change.
PersistenceAPI api = Persistence.get(config);
```

After obtaining a reference to the api, you can use it in four main ways as described above. First of all, there are two main convenience methods for saving and loading a Network specifically...

```Java
Network network = ...
api.store(network);
```







