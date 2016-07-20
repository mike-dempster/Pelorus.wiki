# BaseReadOnlyRepository.QueryAll(*TEntity*) Method 
 

Query the data context for a collection of entities.

**Namespace:**&nbsp;<a href="55312241">Pelorus.Data.EntityFramework</a><br />**Assembly:**&nbsp;Pelorus.Data.EntityFramework (in Pelorus.Data.EntityFramework.dll) Version: 1.0.1.2 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public virtual IEnumerable<TEntity> QueryAll<TEntity>(
	Func<IQueryable<TEntity>, IEnumerable<TEntity>> query
)
where TEntity : class

```

**VB**<br />
``` VB
Public Overridable Function QueryAll(Of TEntity As Class) ( 
	query As Func(Of IQueryable(Of TEntity), IEnumerable(Of TEntity))
) As IEnumerable(Of TEntity)
```

**C++**<br />
``` C++
public:
generic<typename TEntity>
where TEntity : ref class
virtual IEnumerable<TEntity>^ QueryAll(
	Func<IQueryable<TEntity>^, IEnumerable<TEntity>^>^ query
)
```


#### Parameters
&nbsp;<dl><dt>query</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">System.Func</a>(<a href="http://msdn2.microsoft.com/en-us/library/bb351562" target="_blank">IQueryable</a>(*TEntity*), <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(*TEntity*))<br />Query delegate to perform the query.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TEntity</dt><dd>Type of the entity that is being queried.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(*TEntity*)<br />Results from the query.

## See Also


#### Reference
<a href="7A83640C">BaseReadOnlyRepository Class</a><br /><a href="55312241">Pelorus.Data.EntityFramework Namespace</a><br />