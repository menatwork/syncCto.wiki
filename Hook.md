# SyncCto Hooks

## syncExecuteFinalOperations

Erlaubt es, am Ende einer Synchronisation, Funktionen aufzuführen. 

Bei 'syncTo' werden die Funktionen auf der Client-Seite ausgeführt während bei einem 'syncFrom' die Funktionen auf Server-Seite ausgeführt werden.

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