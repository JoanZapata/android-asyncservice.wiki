There's a lot to say about caching, many existing patterns which might fit your situation or not. That's why Kiss doesn't do anything by default, and provides you with some methods to implement your own caching strategy, as you've seen before: ```cache(key, value)``` and ```getCached(key)```.

For common patterns, Kiss provides annotation to make things easier.

## Pattern 1: Cache-Then-Call

This pattern is actually the one that pushed me to write this lib. I described it in an [article](http://blog.joanzapata.com/robust-architecture-for-an-android-app/) right before I started working on Kiss. The need here is to display something to the user as soon as possible.

Let's say we want to retrieve the user contacts.

```java
@KissService
public class DemoService {
   public List<Contact> getContacts(){
      return // …network operation
   }
}
```

Network operations can be very slow. Let's not waste the user's time!
For that, we'll display cache data as soon as possible, then update it with real data when it comes in.

> Reminder: As you learned with [Rule #1](https://github.com/JoanZapata/android-kiss/wiki/Basics#rule-1-by-default-all-methods-in-a-kiss-service-runs-in-a-background-thread-one-after-the-other-its-a-safe-place-to-make-network-call-io-operations-and-other-long-running-tasks), by default in a Kiss service, all methods run one after the other. This "flow" is referred to as a "serial". So, all methods run by default with the same serial. To make sure the cache is retrieved as fast as possible, we'll create a new serial to run all cache-related methods.

![Cache Then Call principle](https://raw.githubusercontent.com/JoanZapata/android-kiss/master/graphics/wiki_cache_1.png)

Here's the code.

```java
// 1: The user call getContacts()
@Serial("CACHE") public List<Contact> getContacts() {

    // 2: Check the cache, and send it if not empty
    List<Contact> cache = getCachedList("CONTACTS", Contact.class);
    if (cache != null) send(cache);

    // 3: Make the actual network call
    getContactsAsync();
    return null;
}

// Implicit serial "DEFAULT"
protected List<Contact> getContactsAsync() {
    // 3bis: Make the network call
    List<Contact> contacts = // …network operation

    // 4: Update the cache
    cacheList("CONTACTS", contacts);

    // 5: Send the result back to the caller
    return contacts;
}
```

That's **way too much**!

Because it's a common pattern, Kiss has a dedicated annotation for it, so all of this become a one-liner.

```java
@CacheThenCall
public List<Contact> getContacts(){
   return // …network operation
}
```

You're free to use the key you want for the cache. You can include parameter values using brackets.

```java
@CacheThenCall(key="CONTACTS:{group}")
public List<Contact> getContacts(int group){
   return // …network operation
}
```

> By default, the generated cache key includes the class name, method name, and parameter values. For example, if your method is ```getUser(String username)```, the default cache key could be for example ```"DemoService.getUser(joan)"```.

### Next step: [handle exceptions](Handle Exceptions)