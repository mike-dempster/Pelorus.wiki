# XmlSchemaPropertyConfiguration(*T*, *TProperty*).IsElement Method (String, Boolean)
 

The property represents an XML element.

**Namespace:**&nbsp;<a href="df0a7d1f-419d-c32c-88f1-a7ac34051e52">Pelorus.Core.Xml.Serialization</a><br />**Assembly:**&nbsp;Pelorus.Core (in Pelorus.Core.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public XmlSchemaPropertyConfiguration<T, TProperty> IsElement(
	string elementName,
	bool isNullable
)
```

**C#**<br />
``` C#
public XmlSchemaPropertyConfiguration<T, TProperty> IsElement(
	string elementName,
	bool isNullable
)
```

**VB**<br />
``` VB
Public Function IsElement ( 
	elementName As String,
	isNullable As Boolean
) As XmlSchemaPropertyConfiguration(Of T, TProperty)
```

**VB**<br />
``` VB
Public Function IsElement ( 
	elementName As String,
	isNullable As Boolean
) As XmlSchemaPropertyConfiguration(Of T, TProperty)
```

**C++**<br />
``` C++
public:
XmlSchemaPropertyConfiguration<T, TProperty>^ IsElement(
	String^ elementName, 
	bool isNullable
)
```

**C++**<br />
``` C++
public:
XmlSchemaPropertyConfiguration<T, TProperty>^ IsElement(
	String^ elementName, 
	bool isNullable
)
```

**F#**<br />
``` F#
member IsElement : 
        elementName : string * 
        isNullable : bool -> XmlSchemaPropertyConfiguration<'T, 'TProperty> 

```

**F#**<br />
``` F#
member IsElement : 
        elementName : string * 
        isNullable : bool -> XmlSchemaPropertyConfiguration<'T, 'TProperty> 

```


#### Parameters
&nbsp;<dl><dt>elementName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Name of the element that the property represents.</dd><dt>isNullable</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Indicates if the element is nullable.</dd></dl>

#### Return Value
Type: <a href="a985e3ce-1518-a4c9-21db-c6e6b710d235">XmlSchemaPropertyConfiguration</a>(<a href="a985e3ce-1518-a4c9-21db-c6e6b710d235">*T*</a>, <a href="a985e3ce-1518-a4c9-21db-c6e6b710d235">*TProperty*</a>)<br />The property's updated configuration.

## See Also


#### Reference
<a href="a985e3ce-1518-a4c9-21db-c6e6b710d235">XmlSchemaPropertyConfiguration(T, TProperty) Class</a><br /><a href="2dd2b9d9-275d-60de-f813-d6f498b26619">IsElement Overload</a><br /><a href="df0a7d1f-419d-c32c-88f1-a7ac34051e52">Pelorus.Core.Xml.Serialization Namespace</a><br />