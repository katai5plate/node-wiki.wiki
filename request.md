# インストール
```coffee
yarn add request
```

# GET
```js
const r = require('request');
const get = (req,URL)=>{
	req.get({
		uri: URL,
		headers: {'Content-type': 'application/json'},
		json: true
	}, (e, r, data)=>{
		console.log(data);
	});
};
get(r,"www.blah.blah");
```

# GET+Auth
```js
const r = require('request');
const geta = (req,URL,auth)=>{
	req.get({
		uri: URL,
		headers: {'Content-type': 'application/json'},
		json: true,
		auth: auth
	}, (e, r, data)=>{
		console.log(data);
	});
};
geta(r,"www.blah.blah",{userid:114514,password:"YJSNPI"});
```

# POST
```js
const r = require('request');
const post = (req,URL,json)=>{
	req.post({
		uri: URL,
		headers: {'Content-type': 'application/json'},
		json: json
	},(e, r, data)=>{
		console.log(data);
	});
};
post(r,"www.blah.blah",{unko:"shoot"});
```