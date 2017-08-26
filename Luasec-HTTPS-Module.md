The HTTPS module (https.lua) is the result of integrating the HTTP functions from Luasocket into the Luasec module itself. The parameters are same as the Luasocket HTTP module with support for extra parameters. 

A sample request to https://google.com would look like this. 

```
local https = require("ssl.https")
local ltn12 = require('ltn12')
local result_table = {}

local function doreq(url)
	local reqt = {
	  url = url,
	  redirect = true,
	  -- unsaferedirect = true,     --> settings this parameter allows https-> http redirect
	  target = {},
	  proxy = "http://172.28.128.1:4444",
	}
	reqt.sink = ltn12.sink.table(result_table)

	local result, code, headers, status = https.request(reqt)
	print("Fetching:",url,"==>",code, status)
	if result then for k,v in pairs(headers) do print("",k,v) end end
	if result then for k,v in pairs(result_table) do print("",k,v) end end
	print(result)
	return result, code, headers, status
end

-- local result, code, headers, status = doreq("http://example.com")--simple http 
-- local result, code, headers, status = doreq("http://goo.gl/tBfqNu") -- http --> http redirect

-- local result, code, headers, status = doreq("https://example.com") --simple https
local result, code, headers, status = doreq("https://google.com")  -- https --> https redirect

-- local result, code, headers, status = doreq("http://goo.gl/UBCUc5")  -- http --> https redirect
-- local result, code, headers, status = doreq("https://goo.gl/tBfqNu")  -- https --> http security test case 

```

The `https.request` function takes all the parameters from Luasocket with an extra option of `unsaferedirects`. When this option is set to `true` then the library follows redirects from `https` to `http`. 

