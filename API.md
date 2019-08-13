# safetyExplorerSuite
`object`

The safetyExplorerSuite namespace represented as an object whose properties and methods provide access to the functions needed to create and modify `explorer` objects.

## safetyExplorerSuite.createExplorer(element, config)
a factory to create an explorer.

**returns:** `explorer`

| Param | Type | Description |
| --- | --- | --- |
| element | `string` | CSS selector identifying the element in which to create the chart; defaults to `"body"` |
| config | `object` | config object specifying all options for how the explorer is to appear and behave; see [Configuration](Configuration) |

# explorer
`object`

An explorer object, typically created by the `safetyExplorerSuite.createExplorer()` method. 

## explorer.init(dataArray, loadcsv=false, sdtm=false)
`function`

A function to initialize an explorer. `dataArray` is an array of objects providing data for the various safety charts, either via paths to comma-delimited data files (when `loadcsv=true`) or by providing valid json data for each chart (when `loadcsv=false`, which is the default). Expects sdtm data if `sdtm=true` and merged analysis AdAM-like data otherwise. Full specifications for the dataArray object are provided below.

## explorer.on(event, callback)

A method for attaching a callback function to be called at a given point in the safety explorer's lifecycle; the `this` context of the callback is automatically assigned to the current explorer object, so that its properties can be accessed like so:

```javascript
myExplorer.on('datatransform', function(){
  console.log(this.data)
});
```

| Param | Type | Description |
| --- | --- | --- |
| event | `string` | point in the chart lifecycle at which to fire the associated callback; can be `"datatransform"`, `"chartconfig"` and `"chartinit"` |
| callback | `function` | function to run at the specified point in the chart lifecycle |


# dataArray
`array` of `object`

An object describing the data used in `explorer.init()`

## dataArray[].type
`string` **required**

A string specifying the type of file. Valid entries are "AEs" and "Labs" when `sdtm==false`, and "DM", "AE" and "BDS" when `sdtm==true`

## dataArray[].path
`string`

Path to a comma-delimited (.csv) file to be loaded using [d3.csv()](https://github.com/d3/d3-3.x-api-reference/blob/master/CSV.md). Only used when `loadcsv=true` in `explorer.init()`. 

## dataArray[].raw
`object`

An object containing the raw data for the data formatted using the standard format used by [d3.csv()](https://github.com/d3/d3-3.x-api-reference/blob/master/CSV.md) (an array of objects, with one object per row of data). This is loaded using `dataArray[].path` when `loadcsv=true`, but should be provided by the user when `loadcsv=false`. 



