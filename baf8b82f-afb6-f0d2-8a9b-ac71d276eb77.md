# BaseRepository(*TEntity*, *TKey*).UpdateAsync Method (*TEntity*, CancellationToken, Expression(Func(*TEntity*, Object))[])
 

Update the identified properties on an existing entity asynchronously.

**Namespace:**&nbsp;<a href="53d0631f-a29a-9e95-9602-cd5acf55bc2c">Pelorus.Core.Data.EntityFramework</a><br />**Assembly:**&nbsp;Pelorus.Core.Data.EntityFramework (in Pelorus.Core.Data.EntityFramework.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public virtual Task<TEntity> UpdateAsync(
	TEntity entity,
	CancellationToken cancellationToken,
	params Expression<Func<TEntity, Object>>[] modifiedProperties
)
```

**C#**<br />
``` C#
public virtual Task<TEntity> UpdateAsync(
	TEntity entity,
	CancellationToken cancellationToken,
	params Expression<Func<TEntity, Object>>[] modifiedProperties
)
```

**VB**<br />
``` VB
Public Overridable Function UpdateAsync ( 
	entity As TEntity,
	cancellationToken As CancellationToken,
	ParamArray modifiedProperties As Expression(Of Func(Of TEntity, Object))()
) As Task(Of TEntity)
```

**VB**<br />
``` VB
Public Overridable Function UpdateAsync ( 
	entity As TEntity,
	cancellationToken As CancellationToken,
	ParamArray modifiedProperties As Expression(Of Func(Of TEntity, Object))()
) As Task(Of TEntity)
```

**C++**<br />
``` C++
public:
virtual Task<TEntity>^ UpdateAsync(
	TEntity entity, 
	CancellationToken cancellationToken, 
	... array<Expression<Func<TEntity, Object^>^>^>^ modifiedProperties
)
```

**C++**<br />
``` C++
public:
virtual Task<TEntity>^ UpdateAsync(
	TEntity entity, 
	CancellationToken cancellationToken, 
	... array<Expression<Func<TEntity, Object^>^>^>^ modifiedProperties
)
```

**F#**<br />
``` F#
abstract UpdateAsync : 
        entity : 'TEntity * 
        cancellationToken : CancellationToken * 
        modifiedProperties : Expression<Func<'TEntity, Object>>[] -> Task<'TEntity> 
override UpdateAsync : 
        entity : 'TEntity * 
        cancellationToken : CancellationToken * 
        modifiedProperties : Expression<Func<'TEntity, Object>>[] -> Task<'TEntity> 
```

**F#**<br />
``` F#
abstract UpdateAsync : 
        entity : 'TEntity * 
        cancellationToken : CancellationToken * 
        modifiedProperties : Expression<Func<'TEntity, Object>>[] -> Task<'TEntity> 
override UpdateAsync : 
        entity : 'TEntity * 
        cancellationToken : CancellationToken * 
        modifiedProperties : Expression<Func<'TEntity, Object>>[] -> Task<'TEntity> 
```


#### Parameters
&nbsp;<dl><dt>entity</dt><dd>Type: <a href="6903b18a-b648-6ce8-5edd-a103e56c4c4e">*TEntity*</a><br />Updated entity to save.</dd><dt>cancellationToken</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/dd384802" target="_blank">System.Threading.CancellationToken</a><br />Cancellation token for the asynchronous operation.</dd><dt>modifiedProperties</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb335710" target="_blank">System.Linq.Expressions.Expression</a>(<a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a>(<a href="6903b18a-b648-6ce8-5edd-a103e56c4c4e">*TEntity*</a>, <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>))[]<br />Properties to update on the entity.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/dd321424" target="_blank">Task</a>(<a href="6903b18a-b648-6ce8-5edd-a103e56c4c4e">*TEntity*</a>)<br />Updated entity.

#### Implements
<a href="9ea31e66-0806-824a-9d86-a84bee56371e">IBaseRepository(TEntity, TKey).UpdateAsync(TEntity, CancellationToken, Expression(Func(TEntity, Object))[])</a><br />

## See Also


#### Reference
<a href="6903b18a-b648-6ce8-5edd-a103e56c4c4e">BaseRepository(TEntity, TKey) Class</a><br /><a href="6f9b08d7-2b06-5374-bd89-8feb6a6b79ab">UpdateAsync Overload</a><br /><a href="53d0631f-a29a-9e95-9602-cd5acf55bc2c">Pelorus.Core.Data.EntityFramework Namespace</a><br />