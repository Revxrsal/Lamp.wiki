Permission readers provide a convenient way to register custom implementations of [CommandPermission](https://github.com/Revxrsal/Lamp/blob/master/common/src/main/java/revxrsal/commands/command/CommandPermission.java)s. With their ability to check against custom annotations, it is possible to include more than one annotation and more than one implementation for command permissions.

# Usage
All permission readers must inherit from [`PermissionReader`](https://github.com/Revxrsal/Lamp/blob/master/common/src/main/java/revxrsal/commands/process/PermissionReader.java), and should be registered with [`CommandHandler#registerPermissionReader(PermissionReader)`](https://github.com/Revxrsal/Lamp/blob/master/common/src/main/java/revxrsal/commands/CommandHandler.java#L133)

# Examples
We may want to make a command executable only by the root user. 

Let's start by creating our custom `AccessibleByUser` annotation
```java
@DistributeOnMethods // if we put this on a class then it's effectively on all methods.
@Retention(RetentionPolicy.RUNTIME)  
@Target({ElementType.METHOD, ElementType.TYPE})  
public @interface AccessibleByUser {  
      
    String value();      
}
```

We can check against custom annotations using `ExecutableCommand#getAnnotation(type)`:
```java
public enum UserPermissionReader implements PermissionReader {
    INSTANCE;

    @Override public @Nullable CommandPermission getPermission(@NotNull ExecutableCommand command) {
        AccessibleByUser user = command.getAnnotation(AccessibleByUser.class);
        if (user == null) { 
            // command does not have @AccessibleByUser
            return null;
        }
        
        // get the user's name
        String currentUser = System.getProperty("user.name");
        return actor -> currentUser.equals(user.value());
    }
}
```

Finally, we register our permission reader:
```java
CommandHandler handler = ...;  
handler.registerPermissionReader(UserPermissionReader.INSTANCE);
```

We can then easily now mark root-only commands using our new annotation:
```java

    @Command("something dangerous")
    @AccessibleByUser("root")
    public void doSomethingDangerous(CommandActor actor) {
       ...
    }

```