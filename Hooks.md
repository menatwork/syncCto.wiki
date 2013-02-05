## syncExecuteFinalOperations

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

## syncDBUpdateBeforeDrop
Only for SyncTo.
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

