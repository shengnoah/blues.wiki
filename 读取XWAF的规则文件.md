在之前的工程中，我们直接引入了XWAF的规则文件，我们在此模拟读入一个标准的XWAF的JSON规则文件到Share.Diction中。

app.lua

```lua
app:get("/xwaf", function(request,id)
    --local xwaf = {Id=25, RuleType="args", RuleItem="(onmouseover|onerror|onload)\\="}
    local json_text = bjson.loadf("./app/data/rules/args.rule", env)
    local t = bjson.decode(json_text)

    buffer.sett("args", t)
    meta = buffer.gett("args")
    ngx.say(bjson.pprint(meta))
    ngx.say(bjson.pprint(xwaf))
end)


app:get("/ltbl", function(request,id)
    local json_text = {Id=25, RuleType="args", RuleItem="(onmouseover|onerror|onload)\\="}
    local t = bjson.decode(json_text)

    buffer.sett("args", t)
    meta = buffer.gett("args")
    ngx.say(bjson.pprint(meta))
    ngx.say(bjson.pprint(xwaf))
end)
```