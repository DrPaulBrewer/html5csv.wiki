basic syntax:

`CSV.begin(datasource)....middleware()....go(finalCallback);`

```javascript
var handler = CSV.begin(datasource)....middleware()....finalize(finalCallback); // returns function

handler();  // same as using ....go(finalCallback)
```

`CSV.extend(middlewareExtensions, sharedExtensions);`
