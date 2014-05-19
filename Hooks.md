## syncExecuteFinalOperations
Call user functions like update db, remove files or anything else. 
Called after main synchronisation (db, files, maintenance).
Called directly on the client.
```php
$GLOBALS['TL_HOOKS']['syncExecuteFinalOperations'][] = array('MyClass', 'MyFunction');
```
```php
class MyClass extends Backend
{
	public function MyFunction()
	{
        	// To something
	}
}
```

## syncDBUpdate
Execute SQL-Commands after DB synchronisation.
Only for SyncTo. SQL is create on Server and send to the client. 
```php
$GLOBALS['TL_HOOKS']['syncDBUpdate'][] = array('MyClass', 'MyFunction');
```
```php
class MyClass extends Backend
{
    public function MyFunction($intClientID, $arrSQL)
    {
        // To something
 
        // Merge last sql with new ones
        return array_merge((array) $arrSQL, array(
                    array(
                        'prepare' => 'DELETE FOMR tl_content WHERE id=?',
                        'execute' => 1,
                    ),
                ));
    }

}
```

## syncDBUpdateBeforeDrop
Execute query command before the old tables are dropped.
Only for SyncTo. SQL is create on Server and send to the client.  
```php
$GLOBALS['TL_HOOKS']['syncDBUpdateBeforeDrop'][] = array('MyClass', 'MyFunction');
```
```php
class MyClass extends Backend
{

    public function MyFunction($intClientID, $arrSyncTables, $arrLastSQL)
    {
        // To something

        // Merge last sql with new ones
        return array_merge( (array) $arrLastSQL ,array(
            array(
                'query' => 'DELETE ...'
            ),
            array(
                'query' => 'INSERT INTO ...'
            ),
            array(
                'query' => 'UPDATE ...'
            ),
        ));
    }

}
```

## syncAdditionalMaintenance
Called after the maintenance from syncCto.

```php
$GLOBALS['TL_HOOKS']['syncAdditionalMaintenance'][] = array('MyClass', 'MyFunction');
```
```php
class MyClass extends Backend
{
	public function MyFunction($arrSetings)
	{
        	// To something
	}
}
```