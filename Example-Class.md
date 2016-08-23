## An example class

```java
/**/
public class MyClass
{
    public static final String MY_TEXT_CONSTANT = "Foobar";

    private final int initial = 0;

    public MyClass( ) {
    
    }

    public void someMethod( )
    {
        final int initial = this.initial;
    }

    /**/
}
/**/
```