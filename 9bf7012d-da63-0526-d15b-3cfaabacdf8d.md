# XmlSerializerContext.Deserialize(*TEntity*) Method (Stream)
 

Deserializes a stream of XML data to an object.

**Namespace:**&nbsp;<a href="df0a7d1f-419d-c32c-88f1-a7ac34051e52">Pelorus.Core.Xml.Serialization</a><br />**Assembly:**&nbsp;Pelorus.Core (in Pelorus.Core.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public TEntity Deserialize<TEntity>(
	Stream xmlStream
)
where TEntity : class

```

**C#**<br />
``` C#
public TEntity Deserialize<TEntity>(
	Stream xmlStream
)
where TEntity : class

```

**VB**<br />
``` VB
Public Function Deserialize(Of TEntity As Class) ( 
	xmlStream As Stream
) As TEntity
```

**VB**<br />
``` VB
Public Function Deserialize(Of TEntity As Class) ( 
	xmlStream As Stream
) As TEntity
```

**C++**<br />
``` C++
public:
generic<typename TEntity>
where TEntity : ref class
TEntity Deserialize(
	Stream^ xmlStream
)
```

**C++**<br />
``` C++
public:
generic<typename TEntity>
where TEntity : ref class
TEntity Deserialize(
	Stream^ xmlStream
)
```

**F#**<br />
``` F#
member Deserialize : 
        xmlStream : Stream -> 'TEntity  when 'TEntity : not struct

```

**F#**<br />
``` F#
member Deserialize : 
        xmlStream : Stream -> 'TEntity  when 'TEntity : not struct

```


#### Parameters
&nbsp;<dl><dt>xmlStream</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">System.IO.Stream</a><br />Stream of XML data representing the object instance.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TEntity</dt><dd>Type represented by the XML document.</dd></dl>

#### Return Value
Type: *TEntity*<br />Instance of the object in the stream.

## See Also


#### Reference
<a href="d9c1cc8a-318c-50bc-8d5a-3177334b837b">XmlSerializerContext Class</a><br /><a href="a0dba990-e107-d613-7d29-c02f629ef608">Deserialize Overload</a><br /><a href="df0a7d1f-419d-c32c-88f1-a7ac34051e52">Pelorus.Core.Xml.Serialization Namespace</a><br />