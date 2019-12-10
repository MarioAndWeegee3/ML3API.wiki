ML3API adds a dynamic config system designed to make configuration easier.
## Creating your Config
In order for the config to work properly, you must register it with the `ConfigManager`.
````
ConfigManager.INSTANCE.set([Identifier], [Config])
````
Here, you pass the _default_ values for your config. This should happen before any code uses the config. The Identifier will determine the folder and file name of the config. _All configs need a folder._ If you don't specify a namespace, the game will use `minecraft`, and this can cause problems. All configs use `.json` files.

To create your default config:
````
new Config.Builder().add([String], [Object]).build();
````
You can repeat `[Config.Builder].add(...)` as many times as you need. The `Object` passed here can be any type, though most non-primitive classes will be converted to `Map<String, Object>`s during runtime. You would get these objects using `[Config].getSubConfig([String])`, and they will work as `Config` objects.
## Using your Config
During the game, you can get current values for your config with `ConfigManager.INSTANCE.getConfig([Identifier])`. You can call `[ConfigManager].set(...)` again to change the internal values. Use `[ConfigManager].refresh([Identifier])` to read from the file into the `ConfigManager`, and `[ConfigManager].write([Identifier])` to write the Config into the file.

### `Config` Methods
* `get([String], Class)` - Gets a value of the given class with the given key. If the value isn't found or isn't an instance of the class, it returns `null`.
    * Arrays, Lists, Sets, etc. are all stored as `ArrayList`s.
* `getInt([String])` - Gets the value at the given key as an Integer.
* `getSubConfig([String])` - Gets the value at the given key as a `Config`. You use this if the `Object` can't be returned correctly by `get(...)`.
* `set([String], [Object])` - Sets the given `Object` at the given key. Call `[ConfigManager].set(...)` after changing the values.
* `setSubConfigVal([String], [String], [Object])` - Calls `set(...)` for the given sub-config.
* `setSubSubConfigVal([String], [String], [String], [Object]`) - Calls `set(...)` for the sub-config in the given sub-config.

See [Tool Builder](https://github.com/MarioAndWeegee3/Tool-Builder) for an example implementation.