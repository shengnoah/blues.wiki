一般情况下，我们可以把一些共享的数据，比如说WAF的Rule定义规则存到Share Diction中，rule以JSON的形式存在于文本文件，我们将这些Rule从文本读入到Share Diction中，在这后每次的用户请求时，把Diction中的数据读取到Lua内存变量中和用户的数据进行比较。

下面是对Share Diction的一些简单的操作封装：

```lua
local json = require "cjson"
local util = require "cjson.util"

local buffer = {}


function buffer.set(_key,_value)
  if _key then
    local g_waf = ngx.shared.g_waf
    g_waf:set(_key, _value)
  end 
end


function buffer.get(_key)
  if _key then
    local g_waf = ngx.shared.g_waf
    local value = g_waf:get(_key)
    return value
  end 
end

function buffer.sett(_key,_value)
  if type(_value) != "table" then return end 
  if _key then
    local g_waf = ngx.shared.g_waf    
    local json_value = json.encode(_value)
    g_waf:set(_key, json_value)    
  end 
end


function buffer.gett(_key) 
  if _key then
    local g_waf = ngx.shared.g_waf
    local value = g_waf:get(_key)
    if value then
      local table_value = json.decode(value)    
      return table_value
    end 
  end 
end
return buffer
```
然后，我们可以实验在content阶段，通过这个库读取rule结构,从文件读取到Table变量中，然后把Table变量通过转成JSON字符串存到Share Diction中，再从Share Diction中读出到Table中，我们模式这个过程，然后把这个过程放到init阶段完成。

