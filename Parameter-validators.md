Many times we do not want to accept every single valid parameter value, and would like to enforce more constraints to ensure no bugs or undefined behaviors occur.

This can be achieved by writing checks in the command for validating the value to our needs, however, many times these checks get repetitive and unneeded.  

This is where parameter validators come to help: With their ability to check against custom annotations, it is possible to run extra checks on parameters of a specific type. This can be incredibly useful for quickly validating parameters without having to repeat certain method calls or such.

# Usage
All parameter validators must inherit from [ParameterValidator](https://github.com/Revxrsal/Lamp/blob/master/common/src/main/java/revxrsal/commands/process/ParameterValidator.java), and must be registered with `CommandHandler#registerParameterValidator(Class, ParameterValidator)`.

Parameter validators are flexible in the following cases:
- inheritance
- wrapper <-> primitive classes, for example, all numerical primitive types as well as their wrapper counterparts can share a single ParameterValidator for type `Number`.

# Example

1. Positive number validator

We can write a validator that makes sure all numerical values annotated with our custom `@Positive` annotation are greater than 0.
```java
@Target(ElementType.PARAMETER)  
@Retention(RetentionPolicy.RUNTIME)  
public @interface Positive {}
```

```java
commandHandler.registerParameterValidator(Number.class, (value, parameter, actor) -> {
   if (parameter.hasAnnotation(Positive.class)) {
        if (value.doubleValue() <= 0)
           throw new CommandErrorException("Input value must be greater than zero! Found: " + value + ".");
   }
});
```

2. File exists validator

We may use files in our program, and hence must ensure that all inputted files exist.
```java
commandHandler.registerParameterValidator(File.class, (file, parameter, actor) -> {  
   if (!file.exists())  
       throw new CommandErrorException("File " + file.getName() + " does not exist!");  
});
```

We can now ensure that all files that get passed into our commands are real files that exist.