## Bun

```lua
---@param pkg string
local function install(pkg)
  os.execute("bun add -g " .. pkg)
end

local function list()
  os.execute "bun pm ls --global"
end

---@param pkg string
local function uninstall(pkg)
  os.execute("bun remove -g " .. pkg)
end

return {
  install = install,
  list = list,
  uninstall = uninstall,
}
```

## Cargo

```lua
---@param pkg string
local function install(pkg)
  if pkg:find "https://" then
    pkg = "--git " .. pkg
  end

  os.execute("cargo install " .. pkg)
end

local function list()
  os.execute "cargo install --list"
end

---@param pkg string
local function uninstall(pkg)
  os.execute("cargo uninstall " .. pkg)
end

return {
  install = install,
  list = list,
  uninstall = uninstall,
  upgrade = install,
}
```

## Go

```lua
---@param pkg string
local function install(pkg)
  local pkgName = ""
  if pkg ~= "." then
    pkgName = pkg .. "@latest"
  end

  os.execute("go install -ldflags='-s -w' -trimpath " .. pkgName)
end

local function list()
  os.execute "ls $(go env GOPATH)/bin"
end

---@param pkg string
local function uninstall(pkg)
  os.execute("rm $(go env GOPATH)/bin/" .. pkg)
end

---@param pkg string
local function upgrade(pkg)
  local pkginfo = io.popen("go version -m $(go env GOPATH)/bin/" .. pkg)
  if not pkginfo then
    error("failed to execute go version -m " .. pkg)
  end

  _ = pkginfo:read()
  ---@type string
  local pkgpath = string.match(pkginfo:read(), "path%s+(%S+)")
  install(pkgpath)
end

return {
  install = install,
  list = list,
  uninstall = uninstall,
  upgrade = upgrade,
}
```

## Homebrew

```lua
---@param pkg string
local function info(pkg)
  os.execute("brew info " .. pkg)
end

---@param pkg string
local function install(pkg)
  os.execute("brew install " .. pkg)
end

local function list()
  os.execute "brew list"
end

---@param pkg string
local function uninstall(pkg)
  os.execute("brew uninstall " .. pkg)
end

local function upgradable()
  os.execute "brew outdated"
end

local function upgrade()
  os.execute "brew upgrade"
end

---@param pkg string
local function why(pkg)
  os.execute("brew uses --installed " .. pkg)
end

return {
  info = info,
  install = install,
  list = list,
  uninstall = uninstall,
  upgradable = upgradable,
  upgrade = upgrade,
  why = why,
}
```

## pacman

```lua
---@param pkg string
local function info(pkg)
  os.execute("pacman -Si " .. pkg)
end

---@param pkg string
local function install(pkg)
  os.execute("pacman -S " .. pkg)
end

local function list()
  os.execute "pacman -Q"
end

---@param pkg string
local function uninstall(pkg)
  os.execute("pacman -Rs " .. pkg)
end

return {
  info = info,
  install = install,
  list = list,
  uninstall = uninstall,
}
```

## PDM

```lua
---@param pkg string
local function install(pkg)
  os.execute("pdm add --global " .. pkg)
end

local function list()
  os.execute "pdm list --global"
end

---@param pkg string
local function upgrade(pkg)
  os.execute("pdm update --global " .. pkg)
end

return {
  install = install,
  list = list,
  upgrade = upgrade,
}
```

## pnpm

```lua
---@param pkg string
local function install(pkg)
  os.execute("pnpm add -g " .. pkg)
end

local function list()
  os.execute "pnpm list -g"
end

---@param pkg string
local function uninstall(pkg)
  os.execute("pnpm remove -g " .. pkg)
end

return {
  install = install,
  list = list,
  uninstall = uninstall,
}
```

## uv 

```lua
---@param pkg string
local function install(pkg)
  os.execute("uv tool install " .. pkg)
end

local function list()
  os.execute "uv tool list"
end

---@param pkg string
local function upgrade(pkg)
  os.execute("uv tool upgrade " .. pkg)
end

return {
  install = install,
  list = list,
  upgrade = upgrade,
}
```
