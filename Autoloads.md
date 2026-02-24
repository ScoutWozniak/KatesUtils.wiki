Autoloads allow for any component marked with the Autoload attribute to be automatically added to the scene on first play.  This takes place in both editor and runtime, allowing to skip the usage of a boot scene.

A component marked as an Autoload can be as simple as the following:
```
[Autoload("Test")]
public class TestAutoload : MonoBehaviour
{
    void Start()
    {
        Debug.Log("Auto loaded!"); 
    }   
}
```


To retrieve any autoload, call the following:

```
if (AutoloadManager.TryGetAutoload<TestAutoload>(out var al))
{
    Debug.Log(al);
}
```