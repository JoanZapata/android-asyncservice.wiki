There's a lot to say about caching, many existing patterns which might fit your situation or not. That's why Kiss doesn't cache anything by default, but provides you with some methods to implement your own caching strategy, as you've seen before: ```cache(key, value)``` and ```getCached(key)```.

## Pattern 1: Cache-Then-Call

This pattern is actually the one that pushed me to write this lib. I described it in an [article](http://blog.joanzapata.com/robust-architecture-for-an-android-app/) right before I started working on Kiss. The need here is to display something to the user as soon as possible. Let's say we want to retrieve the user contacts, and it's the first thing we display when he opens the app.

```java
@KissService
public class DemoService {
   public List<Contact> getContacts(){
      return //...
   }
}
```

That's an expansive operation on the server side and this can sometimes take more than 10 seconds. No way the user could wait so long each time he starts the app. Let's not waste its time.

![Cache Then Call principle](https://raw.githubusercontent.com/JoanZapata/android-kiss/master/graphics/wiki_cache_1.png)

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

protected List<Contact> getContactsAsync() {
    // 3bis: Make the network call
    List<Contact> contacts = null; //...

    // 4: Update the cache
    cacheList("CONTACTS", contacts);

    // 5: Send the result back to the caller
    return contacts;
}
```

### Next step: [handle exceptions](Handle Exceptions)