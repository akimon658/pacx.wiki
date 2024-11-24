## Configuration files

Configuration files should be placed in `$XDG_CONFIG_HOME/pacx`.
If you haven't set `$XDG_CONFIG_HOME`, the default config directory of your OS will be used:

|OS|Config directory|
|---|---|
|Linux|`~/.config/pacx`|
|macOS|`~/Library/Application Support/pacx`|
|Windows|`%APPDATA%\pacx (%USERPROFILE%\AppData\Roaming\pacx)`|

Lua filename excluding extension will be used as a package manager name.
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

If you run `pacx install brew:foo`, function `install` in brew.lua will be executed.

`info`, `install`, `upgrade`, `uninstall` and `why` can receive a package name as a string argument.

## Available commands

|Name (aliases)|Description|
|-|-|
|`help`|Help about any command|
|`info`|Show information about packages|
|`install` (`add`, `i`)|Install packages|
|`list` (`ls`)|List packages|
|`outdated`|Show outdated packages|
|`uninstall` (`delete`, `remove`, `rm`)|Uninstall packages|
|`upgrade`|Upgrade packages|
|`why`|Show why a package is installed|

If you need more commands or aliases, feel free to open an issue!
