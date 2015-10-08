# IContainer.IsRegistered(*TContract*) Method 
 

Checks if the given contract is already registered with the container.

**Namespace:**&nbsp;<a href="247f7d63-dc51-d796-af1a-7300ec264732">Pelorus.Core.IoC</a><br />**Assembly:**&nbsp;Pelorus.Core (in Pelorus.Core.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
bool IsRegistered<TContract>()
where TContract : class

```

**C#**<br />
``` C#
bool IsRegistered<TContract>()
where TContract : class

```

**VB**<br />
``` VB
Function IsRegistered(Of TContract As Class) As Boolean
```

**VB**<br />
``` VB
Function IsRegistered(Of TContract As Class) As Boolean
```

**C++**<br />
``` C++
generic<typename TContract>
where TContract : ref class
bool IsRegistered()
```

**C++**<br />
``` C++
generic<typename TContract>
where TContract : ref class
bool IsRegistered()
```

**F#**<br />
``` F#
abstract IsRegistered : unit -> bool  when 'TContract : not struct

```

**F#**<br />
``` F#
abstract IsRegistered : unit -> bool  when 'TContract : not struct

```


#### Type Parameters
&nbsp;<dl><dt>TContract</dt><dd>Type of the contract to check for registration in the container.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />True if the contract type is already registered with the container otherwise false.

## See Also


#### Reference
<a href="64ee4d60-a3a3-0bc8-b2bf-ff98188c4759">IContainer Interface</a><br /><a href="de8c4939-4e97-746f-f974-cb340a2adcb6">IsRegistered Overload</a><br /><a href="247f7d63-dc51-d796-af1a-7300ec264732">Pelorus.Core.IoC Namespace</a><br />