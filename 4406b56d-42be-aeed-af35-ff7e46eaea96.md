# MathExtensions.Truncate Method (Single, Int32)
 

Truncates a float value to the given number of decimal point precision.

**Namespace:**&nbsp;<a href="e3d29a9c-8548-6c9a-b8da-fa52225a9f3e">Pelorus.Core</a><br />**Assembly:**&nbsp;Pelorus.Core (in Pelorus.Core.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static float Truncate(
	this float source,
	int precision
)
```

**C#**<br />
``` C#
public static float Truncate(
	this float source,
	int precision
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function Truncate ( 
	source As Single,
	precision As Integer
) As Single
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function Truncate ( 
	source As Single,
	precision As Integer
) As Single
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static float Truncate(
	float source, 
	int precision
)
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static float Truncate(
	float source, 
	int precision
)
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member Truncate : 
        source : float32 * 
        precision : int -> float32 

```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member Truncate : 
        source : float32 * 
        precision : int -> float32 

```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/3www918f" target="_blank">System.Single</a><br />Float value to truncate.</dd><dt>precision</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Number of decimal place precision to truncate to.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/3www918f" target="_blank">Single</a><br />Truncated float value.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/3www918f" target="_blank">Single</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="4527ae47-ee5d-5427-bd95-b866a75e2990">MathExtensions Class</a><br /><a href="4e75ea9b-3dc5-1467-87a8-ea4260417bce">Truncate Overload</a><br /><a href="e3d29a9c-8548-6c9a-b8da-fa52225a9f3e">Pelorus.Core Namespace</a><br />