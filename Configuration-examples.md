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

local function list()
  os.execute "brew list"
end

local function upgrade()
  os.execute "brew upgrade"
end

local function outdated()
  os.execute "brew outdated"
end

return {
  info = info,
  list = list,
  upgrade = upgrade,
  outdated = outdated,
}
```
