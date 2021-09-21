Context resolvers are resolvers for command parameters that only get their value from the command's execution context, and do not need the command's input arguments.

They are mostly useful when we need a shorter way of computing certain values which are context-aware and do not need access to the input. Context resolvers may also be used to return singletons, which can be helpful in reducing the code required to access these values.

# Usage
All context resolvers must inherit from [ContextResolver](https://github.com/Revxrsal/Lamp/blob/master/common/src/main/java/revxrsal/commands/process/ContextResolver.java), and need to be registered using any of the `CommandHandler#registerContext...` methods.

# Example
We can register a context resolver that returns the JDA user's current guild:
```java
registerContextResolver(Guild.class, new ContextResolver<Guild>() {
   @Override public Guild resolve(@NotNull CommandActor actor, @NotNull CommandParameter parameter, @NotNull ExecutableCommand command) throws Throwable {
        return actor.as(JDAActor.class).checkInGuild(command).getGuild();
   }
});
``` 
Or, as a lambda:
```java
registerContextResolver(Guild.class, (actor, parameter, command) -> actor.as(JDAActor.class).checkInGuild(command).getGuild());
```
# ContextResolverFactory
Sometimes we may need to use or return the same ContextResolver for more than one type, for example, those parameters with a specific annotation, or subclasses of an interface or class. For this, we can use [ContextResolverFactories](https://github.com/Revxrsal/Lamp/blob/master/common/src/main/java/revxrsal/commands/process/ContextResolverFactory.java).

**For example**, we may want to register a factory for parameters annotated with `@LookingLocation` for `org.bukkit.Location` as the player's looking location value, otherwise we want to return their own location:
```java
@Target(ElementType.PARAMETER)  
@Retention(RetentionPolicy.RUNTIME)  
public @interface LookingLocation {}
```
Then create our 
```java
public class LocationFactory implements ContextResolverFactory {
 
    @Override public @Nullable ContextResolver<?> create(@NotNull CommandParameter parameter) {
        if (parameter.getType() != Location.class) return null;
        if (parameter.hasAnnotation(LookingLocation.class)) {
            return (actor, param, command) -> {
                Player player = actor.as(BukkitCommandActor.class).requirePlayer();
                return player.getTargetBlock(null, 200).getLocation();
            };
        }
        return (actor, param, command) -> actor.as(BukkitCommandActor.class).requirePlayer().getLocation();
    }
}
```