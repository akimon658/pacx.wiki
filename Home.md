## Configuration files

Configuration files should be placed in `$XDG_CONFIG_HOME/pacx`.
If you haven't set `$XDG_CONFIG_HOME`, the default config directory of your OS will be used.
For more details about the config location, please see [adrg/xdg](https://github.com/adrg/xdg).

Lua filename excluding extension will be used as executable name (e.g. brew.lua for `brew` command).
In the file, you can set functions called by `pacx`'s corresponding subcommands like below.

```lua
return {
  install = function(pkg)
    os.execute("brew install " .. pkg)
  end,
  outdated = function()
    os.execute "brew outdated"
  end,
}
```

`info`, `install`, `upgrade`, `uninstall` and `why` can receive a package name as a string argument.

## Available commands

|Name (aliases)|Description|
|-|-|
|`completion`|Generate the autocompletion script for the specified shell|
|`help`|Help about any command|
|`info`|Show information about packages|
|`install` (`add`, `i`)|Install packages|
|`list` (`ls`)|List packages|
|`outdated`|Show outdated packages|
|`uninstall` (`delete`, `remove`, `rm`)|Uninstall packages|
|`upgrade`|Upgrade packages|
|`why`|Show why a package is installed|

If you need more commands or aliases, feel free to open an issue!
