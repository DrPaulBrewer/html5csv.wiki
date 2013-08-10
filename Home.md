# html5csv.js 

defines a single global object CSV

useful for defining operations on tabular or matrix data 

## usage 

### can chain as many "middleware" calls as you like, go begins execution of the chain
`CSV.begin(datasource)....middleware()....go(finalCallback);`

### can also create functions to call later, that represent the entire chained workflow
```javascript
var handler = CSV.begin(datasource)....middleware()....finalize(finalCallback); // returns function


handler();  // same as using ....go(finalCallback)
// or maybe use it with jQuery. multiple calls to "handler()" are automatically debounced
$('#someButton').on('click', handler);
```

## defining extensions
`CSV.extend(middlewareExtensions, sharedExtensions);`

### A simple middleware extension to replace the data rows with the differences between rows, starting at 1
```javascript
var extension = {
    'diff':  function(){
        var shared = this; // pick up shared object from this, will be set internally by func.apply
        // the rows of data are in shared.data.rows
        // this code assumes shared.data.rows[0] is a header row, and later rows are numeric data  
        var newrows = [shared.data.rows[0].slice(0)]; // copy old header row
        var i,l,j,k,newrow,r0,r1;
        for(i=2,l=shared.data.rows.length;i<l;++i){
            newrow = [];
            r0 = shared.data.rows[i-1];
            r1 = shared.data.rows[i];
            for(j=0,k=r0.length;j<k;++j) newrow[j]=r1[j]-r0[j]
            newrows.push(newrow);
        }
        shared.data.rows = newrows;
    }
};

CSV.extend(extension); // attach to list of known middleware

CSV.begin(datasource)...diff()....go();  // diff should now work
