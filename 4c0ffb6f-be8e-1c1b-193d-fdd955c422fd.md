# XmlSerializerContext.Serialize Method (XmlWriter, Object, XmlSerializerNamespaces, String)
 

Serializes an object and outputs the XML to the given stream.

**Namespace:**&nbsp;<a href="df0a7d1f-419d-c32c-88f1-a7ac34051e52">Pelorus.Core.Xml.Serialization</a><br />**Assembly:**&nbsp;Pelorus.Core (in Pelorus.Core.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public void Serialize(
	XmlWriter xmlWriter,
	Object o,
	XmlSerializerNamespaces namespaces,
	string encodingStyle
)
```

**C#**<br />
``` C#
public void Serialize(
	XmlWriter xmlWriter,
	Object o,
	XmlSerializerNamespaces namespaces,
	string encodingStyle
)
```

**VB**<br />
``` VB
Public Sub Serialize ( 
	xmlWriter As XmlWriter,
	o As Object,
	namespaces As XmlSerializerNamespaces,
	encodingStyle As String
)
```

**VB**<br />
``` VB
Public Sub Serialize ( 
	xmlWriter As XmlWriter,
	o As Object,
	namespaces As XmlSerializerNamespaces,
	encodingStyle As String
)
```

**C++**<br />
``` C++
public:
void Serialize(
	XmlWriter^ xmlWriter, 
	Object^ o, 
	XmlSerializerNamespaces^ namespaces, 
	String^ encodingStyle
)
```

**C++**<br />
``` C++
public:
void Serialize(
	XmlWriter^ xmlWriter, 
	Object^ o, 
	XmlSerializerNamespaces^ namespaces, 
	String^ encodingStyle
)
```

**F#**<br />
``` F#
member Serialize : 
        xmlWriter : XmlWriter * 
        o : Object * 
        namespaces : XmlSerializerNamespaces * 
        encodingStyle : string -> unit 

```

**F#**<br />
``` F#
member Serialize : 
        xmlWriter : XmlWriter * 
        o : Object * 
        namespaces : XmlSerializerNamespaces * 
        encodingStyle : string -> unit 

```


#### Parameters
&nbsp;<dl><dt>xmlWriter</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/5y8188ze" target="_blank">System.Xml.XmlWriter</a><br />XML writer to output the serialized object graph to.</dd><dt>o</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />Object to serialize.</dd><dt>namespaces</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/8e2fsfb7" target="_blank">System.Xml.Serialization.XmlSerializerNamespaces</a><br />Namespaces to use for the serialize process.</dd><dt>encodingStyle</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Encoding style to use for the serialize process.</dd></dl>

## See Also


#### Reference
<a href="d9c1cc8a-318c-50bc-8d5a-3177334b837b">XmlSerializerContext Class</a><br /><a href="b43fa070-5667-2f4b-20d9-18ec41c4f3a5">Serialize Overload</a><br /><a href="df0a7d1f-419d-c32c-88f1-a7ac34051e52">Pelorus.Core.Xml.Serialization Namespace</a><br />