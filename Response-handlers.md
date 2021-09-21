Response handlers provide a convenient way to handle values returned from command methods.

**Quite often, you may end up with a repetitive pattern**: create response, reply to actor, return, and this may quickly build up and make your code unreadable or simply cluttered.

Response handlers can be used to provide a less verbose way of handling these.

# Usage
All response handlers must inherit from [ResponseHandler](https://github.com/Revxrsal/Lamp/blob/master/common/src/main/java/revxrsal/commands/process/ResponseHandler.java), and registered with [CommandHandler#registerResponseHandler(Class, ResponseHandler)](https://github.com/Revxrsal/Lamp/blob/master/common/src/main/java/revxrsal/commands/CommandHandler.java#L257).

**It is also possible to return CompletionStages (e.g CompletableFuture) from command methods** without having to register them explicitly.

# Example
We may want to provide a more straightforward way of replying. For example, we would return strings directly from our command methods with their values instantly sent to the command actor.

```java
CommandHandler handler = ...;
handler.registerResponseHandler(String.class, new ResponseHandler<String>() {
      @Override public void handleResponse(String response, @NotNull CommandActor actor, @NotNull ExecutableCommand command) {
         actor.reply(response);
      }
});
```
or, as a lambda:
```java
commandHandler.registerResponseHandler(String.class, (response, actor, command) -> actor.reply(response));
```
Even a shorter way, using `ResponseHandler#reply()`:
```java
commandHandler.registerResponseHandler(String.class, ResponseHandler::reply);
```
We can use strings to directly return from our methods as a more convenient way of replying:
```java
@Command("hello")  
public String hello() {  
    return "Hello, world!";  
}
```