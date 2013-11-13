for more info, checkout [test files](https://github.com/leungwensen/pastry/tree/master/spec) or [documents](https://github.com/leungwensen/pastry/tree/master/doc) or the [source code](https://github.com/leungwensen/pastry/tree/master/js)

### done list

#### pastry.js

```javascript
    PT.isBool(value)
    PT.isDef(value)
    PT.isFunc(value)
    PT.isNum(value)
    PT.isStr(value)
    PT.isObj(value)
```

#### pastry.bool.js

#### pastry.string.js

```javascript
    string.trim()
    string.uc()
    string.lc()
    string.toInt()
```

#### pastry.date.js

```javascript
    date.stringf([pattern])
```

#### pastry.object.js

```javascript
    object.hasKey(key) || object.has(key)
    object.forEach(callback[, thisObj]) || object.each(callback[, thisObj])
    Object.keys(obj)
    object.keys()
    Object.values(obj)
    object.values()
    object.hasValue(value) || object.hasVal(value)
```

#### pastry.number.js

```javascript
    number.stringf([option])
```

#### pastry.function.js

#### pastry.array.js

```javascript
    array.indexOf(searchElement[, fromIndex])
    array.lastIndexOf(searchElement[, fromIndex])
    array.every(callback[, thisObj])
    array.filter(callback[, thisObj])
    array.forEach(callback[, thisObj]) || array.each(callback[, thisObj])
    array.map(callback[, thisObj])
    array.some(callback[, thisObj])
    array.reduce(callback[, thisObj])
    array.reduceRight(callback[, thisObj])
    array.binarySearch(element, compareFunc)
    array.remove([fromIndex[, toIndex]])
    array.replace(element, withElement)
    array.intersection(that)
    array.complement(that)
    array.intersection(that)
    array.uniq()
```

#### pastry.json.js

```javascript
    PT.JSON.stringify(value)
    PT.JSON.parse(string)
```

#### pastry.enviroment.js

```javascript
    PT.initUA()
    PT.PL || PT.platform
    PT.PLUG || PT.plugins
    PT.VER || PT.versions
    PT.HOST
    PT.DOC
    PT.UA || PT.userAgent
    PT.detectPL(platformStr)
    PT.detectPLUG(plugins)
    PT.detectVer(userAgent)
```

#### pastry.querystring.js

```javascript
    PT.QueryStr.parse(qs)
    PT.QueryStr.stringify(object)
    PT.QueryStr.escape(str)
    PT.QueryStr.unescape(str)
```

#### pastry.io.js

```javascript
    PT.ajax(uri, option)
    PT.get(uri, option)
    PT.post(uri, option)
```

### todo list