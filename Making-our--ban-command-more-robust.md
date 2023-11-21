In the previous tutorial, we built a basic `/ban` command. It has a few problems, however:

- The command is executable by anyone (!)
- The command has no description in Bukkit's `/help`
- The `reason` is required, but our command should be executable even if no reason was provided.

We will fix this in our command. We also will enable native completions so it looks prettier!

## Adding a permission

Adding a permission can be done using `@CommandPermission`:

```diff
+ @CommandPermission("sunbans.command.ban")
@Command({"ban", "sunbans ban"})
public void ban(BukkitCommandActor actor, OfflinePlayer target, String reason) {
    // ...
}
```

That's it! Our command now will only be executable by those who have the `sunbans.command.ban` permission.

## Adding a description

Similar to above, we can specify a description using `@Description`:

```diff
+ @Description("Bans a player and prevents them from joining the server")
@CommandPermission("sunbans.command.ban")
@Command({"ban", "sunbans ban"})
public void ban(BukkitCommandActor actor, OfflinePlayer target, String reason) {
    // ...
}
```

## Make our `reason` optional
This is also fairly straightforward, we annotate our `reason` parameter with `@Optional`:
```diff
@Description("Bans a player by preventing them from joining the server")
@CommandPermission("sunbans.command.ban")
@Command({"ban", "sunbans ban"})
public void ban(
        BukkitCommandActor actor,
        OfflinePlayer target,
+       @Optional String reason
) {
    // ...
}
```

If the player chooses not to provide a reason, the `reason` parameter will be `null`. 

If it were a numeric value, it would be `zero`.

We can also choose to provide a default value, using `@Default`:

```diff
@Description("Bans a player by preventing them from joining the server")
@CommandPermission("sunbans.command.ban")
@Command({"ban", "sunbans ban"})
public void ban(
        BukkitCommandActor actor,
        OfflinePlayer target,
+       @Default("No reason provided") String reason
) {
    // ...
}
```
Great! 

## Colorful completions
Lamp also provides colorful completions on Minecraft 1.13+, which makes your command look like native Minecraft commands:

Before:


![No Brigadier](https://i.imgur.com/sIhJCr6.png)


After:


![With Brigadier](https://i.imgur.com/f6o4nsI.png)



To enable this, simply add the following line to your command handler:
```diff
@Override
public void onEnable() {
    BukkitCommandHandler handler = BukkitCommandHandler.create(this);
    handler.register(new BansCommand());
+   handler.registerBrigadier();
}
```
That's it! Our command looks much nicer now. In the next tutorial, we will extend our command with a `Duration` parameter, and write our own parser for it. Tons of fun awaiting us!
