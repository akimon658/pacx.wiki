## Config location

Configuration files should be placed in `$XDG_CONFIG_HOME/pacx`.
If you haven't set `$XDG_CONFIG_HOME`, the default config directory of your OS will be used:

|OS|Config directory|
|---|---|
|Linux|`~/.config/pacx`|
|macOS|`~/Library/Application Support/pacx`|
|Windows|`%APPDATA%\pacx (%USERPROFILE%\AppData\Roaming\pacx)`|

## Configuring subcommands

When you execute `pacx` command for the first time, it will create the default configuration file at `$XDG_CONFIG_HOME/pacx/pacx.lua`.
In the file, you can define available subcommands and its aliases.
Default configuration is:

```lua
return {
  subcommands = {
    {
      name = "info",
      description = "Show information about packages",
    },
    {
      name = "install",
      description = "Install packages",
      aliases = {
        "add",
        "i",
      },
    },
    {
      name = "list",
      description = "List packages",
      aliases = {
        "ls",
      },
    },
    {
      name = "unistall",
      description = "Uninstall packages",
      aliases = {
        "delete",
        "remove",
        "rm",
      },
    },
    {
      name = "upgradable",
      description = "List upgradable packages",
      aliases = {
        "outdated",
      },
    },
    {
      name = "upgrade",
      description = "Upgrade packages",
    },
    {
      name = "why",
      description = "Show why a package is installed",
    },
  },
}
```

`name` field of each subcommand is used to determine the Lua function to call.

Actual behavior of each subcommand can be defined in `$XDG_CONFIG_HOME/pacx/[package manager name].lua`.
Imagine you have `$XDG_CONFIG_HOME/pacx/brew.lua` with following content:

```lua
return {
  -- Each function can receive a package name as a string argument
  install = function(pkg)
    os.execute("brew install " .. pkg)
  end,
  -- A function doesn't have to take the argument, if not necessary
  upgradable = function()
    os.execute "brew outdated"
  end,
}
```

With this config, `brew install foo` will be executed if you run `pacx install brew:foo`, and `brew outdated` will be called as you run `pacx upgradable brew`.

## Command-line options

### `--dry-run`

Prints the function you defined without executing.

```sh
pacx install brew --dry-run
```

```lua
  install = function(pkg)
    os.execute("brew install " .. pkg)
  end,
```

### Pass flags to package managers

Pacx supports `--` to pass raw flags to package managers.

```sh
pacx install brew:docker -- --cask
```

To use this syntax, symply add the second argument in the config:

```lua
return {
  install = function(pkg, flags)
    os.execute(string.format("brew install %s %s", pkg, flags))
  end,
}
```
