## Send events

In the previous example, you've seen how to create and use a AsyncService service, with a basic method ```String getUser(String username)```. Only be able to send one single type of result is very limiting. What if you can't find the user? Returning null will never reach the activity back, as you learned with [rule #2](Basics#https://github.com/JoanZapata/android-asyncservice/wiki/Basics#rule-2-keep-in-mind-that-if-you-return-null-from-a-method-in-a-asyncservice-no-message-is-sent-back-to-the-caller).

```java
@AsyncService
public abstract class DemoService implements EnhancedService {

   User getUser(String username){
      User user = // ...
      if (user == null) send(new UserNotFound(username));
      return user;
   }

}
```

So here it is. First you need to make your service ```abstract``` and implement ```EnhancedService```. This will add a few methods to your service. ```send(Object message)``` is one of them. It sends an event exactly as if it was the return of the method, and it's sent back to the caller like any other result.

There is actually an annotation to shorten this code, called ```@Null``` : 

```java
@Null(UserNotFound.class)
User getUser(String username){
   return // ... 
}
```

## Caching

Here's what ```EnhancedService``` adds to your service:

```java
// Send a message to the current caller
void send(Object message);

// Cache an object at the given key (override previous value if any)
void cache(String key, Serializable object);

// Retrieve the cache value at the given key
<T extends Serializable> T getCached(String key, Class<T> returnType);
```

The last two methods access a **persistent key-value storage**, currently backed with [SnappyDB](https://github.com/nhachicha/SnappyDB). SnappyDB is included in the lib, you don't need an extra dependency.

> **Note:** if you store an object ```A``` in the cache, and then update this object in further release (change a field's name, add a field, etc...), the cache is invalidated, so you don't need to care about migration.

In the next part, you'll see typical uses of the cache and how to shorten some common patterns using Kiss features.

### Next step: [caching patterns](Caching Patterns)