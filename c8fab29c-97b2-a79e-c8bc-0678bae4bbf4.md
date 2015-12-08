# ExclusiveLock Class
 

Base class for mutual exclusion providers.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;Pelorus.Core.Synchronization.ExclusiveLock<br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="7d4dc3ce-9c6e-33e5-2aa2-0c3d66a8742d">Pelorus.Core.Synchronization.DistributedExclusiveLock</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="baa21ede-421b-2f68-5624-814ed8f718c0">Pelorus.Core.Synchronization.ProcessExclusiveLock</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="10acaa9d-3513-d443-017d-cbfe0f8d6f62">Pelorus.Core.Synchronization.SystemExclusiveLock</a><br />
**Namespace:**&nbsp;<a href="c3f79b86-df50-5ec2-d362-30f7de7305ca">Pelorus.Core.Synchronization</a><br />**Assembly:**&nbsp;Pelorus.Core (in Pelorus.Core.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public abstract class ExclusiveLock : IDisposable
```

**C#**<br />
``` C#
public abstract class ExclusiveLock : IDisposable
```

**VB**<br />
``` VB
Public MustInherit Class ExclusiveLock
	Implements IDisposable
```

**VB**<br />
``` VB
Public MustInherit Class ExclusiveLock
	Implements IDisposable
```

**C++**<br />
``` C++
public ref class ExclusiveLock abstract : IDisposable
```

**C++**<br />
``` C++
public ref class ExclusiveLock abstract : IDisposable
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
type ExclusiveLock =  
    class
        interface IDisposable
    end
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
type ExclusiveLock =  
    class
        interface IDisposable
    end
```

The ExclusiveLock type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="aad10df2-7f52-031e-4462-85ae33bb03a3">ExclusiveLock</a></td><td>
Creates a new instance of the exclusive lock with the given name.</td></tr></table>&nbsp;
<a href="#exclusivelock-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="cbd2a3be-a6f8-eac4-09c2-4901b8152f02">Name</a></td><td>
Name of the exclusive lock.</td></tr></table>&nbsp;
<a href="#exclusivelock-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="473b181d-d8fd-1c7f-f23e-69175eaaa75f">Dispose()</a></td><td>
Releases the exclusive lock.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="c5a3906b-4fe9-2745-cd47-46c907615728">Dispose(Boolean)</a></td><td>
When overriden in a derived class, disposes of the exclusive lock.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> is equal to the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="eb688ea7-e49d-47f6-e094-31319e9e766c">ExclusionOwned</a></td><td>
Checks if ownership of the lock is already owned by the current thread.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as a hash function for a particular type.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#exclusivelock-class">Back to Top</a>

## See Also


#### Reference
<a href="c3f79b86-df50-5ec2-d362-30f7de7305ca">Pelorus.Core.Synchronization Namespace</a><br />