## First service
Here's a basic Kiss service. All you need is a basic java class annotated with ```@KissService```:

```java
@KissService
public class DemoService {

    public User getUser(String name) {
        return ...;
    }

}
```

**Rule #1:** By default, all methods in a Kiss service runs in a background thread, one after the other. It's a safe place to make network call, IO operations and other long running tasks.