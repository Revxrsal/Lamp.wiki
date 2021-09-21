# Auto-Completer
Lamp provides a built-in API for auto-completions and suggestions. These can be helpful for the end-user as it gives a list of recommended or accepted values, or auto-complete long values, hence reducing the time and effort for the command user, as well as the error chance.

# Usage
The full auto-completer functionality can be accessed through [AutoCompleter](https://github.com/Revxrsal/Lamp/blob/master/common/src/main/java/revxrsal/commands/autocomplete/AutoCompleter.java) class, which is accessible from **CommandHandler#getAutoCompleter()**.

It is possible to access completions in multiple ways:
- **By parameter**: By default, it is possible to automatically compute auto completion values by the parameter type. For enums, the suggestions list is the enum constant names in lower-case. For other types, it is possible to register auto completions provider using **AutoCompleter#registerParameterSuggestions(...)**.
- **By string identifier**: It is also possible to bind a suggestions provider to a string key, and access this using the [`@AutoComplete`](https://github.com/Revxrsal/Lamp/blob/master/common/src/main/java/revxrsal/commands/annotation/AutoComplete.java) annotation. See [AutoComplete.java](https://github.com/Revxrsal/Lamp/blob/master/common/src/main/java/revxrsal/commands/annotation/AutoComplete.java) for more information.

# Retrieve a list of suggestions
The **AutoCompleter** provides two straightforward `#complete()` methods for retrieving suggestions:
- [`#complete(CommandActor, ArgumentStack)`](https://github.com/Revxrsal/Lamp/blob/master/common/src/main/java/revxrsal/commands/autocomplete/AutoCompleter.java#L91): Returns a list of suggestions from the given argument stack. This may be more flexible if the list of arguments contains quotes in which it is desired for them to remain unparsed.
- [`#complete(CommandActor, String)`](https://github.com/Revxrsal/Lamp/blob/master/common/src/main/java/revxrsal/commands/autocomplete/AutoCompleter.java#L100): Returns a list of suggestions from the given buffer. **This method will respect quoted strings.**