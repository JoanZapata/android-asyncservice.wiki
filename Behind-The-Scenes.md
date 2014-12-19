First of all, **AsyncService** does not rely heavily upon reflection. It's an annotation processor, which generates code that will call your code directly at runtime, without reflection. The only bit of reflection is done to find and instantiate the injector for your class when you call ```inject()```.

// TODO schema

It generates a subclass of your ```AsyncService``` managing cache and threading for you, and an ```Injector``` for each class using ```@InjectService``` or ```@OnMessage```, to avoid using reflection when you call ```AsyncService.inject()```.