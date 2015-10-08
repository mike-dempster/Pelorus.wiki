# BaseReadOnlyRepository(*TEntity*, *TKey*).GetAll Method (Expression(Func(*TEntity*, Boolean)))
 

Get a collection of entities by the search predicate.

**Namespace:**&nbsp;<a href="53d0631f-a29a-9e95-9602-cd5acf55bc2c">Pelorus.Core.Data.EntityFramework</a><br />**Assembly:**&nbsp;Pelorus.Core.Data.EntityFramework (in Pelorus.Core.Data.EntityFramework.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public virtual IEnumerable<TEntity> GetAll(
	Expression<Func<TEntity, bool>> predicate
)
```

**C#**<br />
``` C#
public virtual IEnumerable<TEntity> GetAll(
	Expression<Func<TEntity, bool>> predicate
)
```

**VB**<br />
``` VB
Public Overridable Function GetAll ( 
	predicate As Expression(Of Func(Of TEntity, Boolean))
) As IEnumerable(Of TEntity)
```

**VB**<br />
``` VB
Public Overridable Function GetAll ( 
	predicate As Expression(Of Func(Of TEntity, Boolean))
) As IEnumerable(Of TEntity)
```

**C++**<br />
``` C++
public:
virtual IEnumerable<TEntity>^ GetAll(
	Expression<Func<TEntity, bool>^>^ predicate
)
```

**C++**<br />
``` C++
public:
virtual IEnumerable<TEntity>^ GetAll(
	Expression<Func<TEntity, bool>^>^ predicate
)
```

**F#**<br />
``` F#
abstract GetAll : 
        predicate : Expression<Func<'TEntity, bool>> -> IEnumerable<'TEntity> 
override GetAll : 
        predicate : Expression<Func<'TEntity, bool>> -> IEnumerable<'TEntity> 
```

**F#**<br />
``` F#
abstract GetAll : 
        predicate : Expression<Func<'TEntity, bool>> -> IEnumerable<'TEntity> 
override GetAll : 
        predicate : Expression<Func<'TEntity, bool>> -> IEnumerable<'TEntity> 
```


#### Parameters
&nbsp;<dl><dt>predicate</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb335710" target="_blank">System.Linq.Expressions.Expression</a>(<a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a>(<a href="8336781f-88af-69c6-e4a1-2d8d7678cb94">*TEntity*</a>, <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>))<br />Search predicate for querying the entities.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(<a href="8336781f-88af-69c6-e4a1-2d8d7678cb94">*TEntity*</a>)<br />Collection of entities that match the search predicate.

#### Implements
<a href="c3fdc4c4-aa77-6da2-a358-48f7b99dd78c">IBaseReadOnlyRepository(TEntity, TKey).GetAll(Expression(Func(TEntity, Boolean)))</a><br />

## See Also


#### Reference
<a href="8336781f-88af-69c6-e4a1-2d8d7678cb94">BaseReadOnlyRepository(TEntity, TKey) Class</a><br /><a href="b72d9c5c-ee23-c039-2066-ec82e807199a">GetAll Overload</a><br /><a href="53d0631f-a29a-9e95-9602-cd5acf55bc2c">Pelorus.Core.Data.EntityFramework Namespace</a><br />