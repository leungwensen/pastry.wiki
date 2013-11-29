for more info, checkout
[test files](https://github.com/leungwensen/pastry/tree/master/spec)
or
[documents](https://github.com/leungwensen/pastry/tree/master/doc)
or
[source code](https://github.com/leungwensen/pastry/tree/master/js)

### done list

#### pastry.core.js

```javascript
    PT.isBool(value)
    PT.isDef(value)
    PT.isFunc(value)
    PT.isNum(value)
    PT.isStr(value)
    PT.isObj(value)

    PT.trim(str)
    PT.uc(str)
    PT.lc(str)
    PT.toInt()

    PT.FMT.date(date, [pattern])
    PT.FMT.num(num, [option])

    PT.hasKey(obj, key) || PT.has(obj, key)
    PT.forEach(obj, callback[, thisObj]) || PT.each(obj, callback[, thisObj])
    PT.keys(obj)
    PT.values(obj)
    PT.hasValue(obj, value) || PT.hasVal(obj, value)

    PT.indexOf(arr, searchElement[, fromIndex])
    PT.lastIndexOf(arr, searchElement[, fromIndex])
    PT.every(arr, callback[, thisObj])
    PT.filter(arr, callback[, thisObj])
    PT.forEach(arr, callback[, thisObj]) || PT.each(arr, callback[, thisObj])
    PT.map(arr, callback[, thisObj])
    PT.some(arr, callback[, thisObj])
    PT.reduce(arr, callback[, thisObj])
    PT.reduceRight(arr, callback[, thisObj])
    PT.binarySearch(arr, element, compareFunc)
    PT.remove(arr, [fromIndex[, toIndex]])
    PT.replace(arr, element, withElement)
    PT.intersection(arr, that)
    PT.complement(arr, that)
    PT.intersection(arr, that)
    PT.uniq(arr)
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

#### pastry.dom.js

```javascript
    PT.DOM.elemHas(name)
    PT.DOM.elemSet(name, Getter[, Setter, option])
```

#### pastry.dom.classlist.js

```javascript
    Element.classList shim
```

#### pastry.dom.dataset.js

```javascript
    Element.dataset shim
```

#### pastry.ui.tabs.js

```javascript
    PT.UI.Tabs($tabs[, option])
```

### todo list
