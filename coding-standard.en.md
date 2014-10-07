# coding standard (in English)

## structure
```bash
./Gruntfile.js -- for gruntjs
./README.md    -- readme file
./benchmark/   -- for benchmark
./bin/         -- scripts
./demo/        -- demos
./dist/        -- middle-built productions (for testing/benchmarking/debuging)
./doc/         -- documents
./package.json -- for npm
./release/     -- releases
./src/         -- source code
./test/        -- tests
```

## comments

### js
```bash
sample.js:

    /*global define, require, module, window, document, chicken, C */ /*jslint es5: false */ /* FOR JSLINT */
    /*
     * @author      : author
     * @date        : 2014-04-26
     * @description : comments for a file, locates on top of all code.
     * @reference   : could be url of a blog or a link to ES5, etc.
     */

    /* CODE */

    // function dateFormatting (date) {
           /*
            * @description : comments for a function, locates on the top of context of the function.
            * @param       : {Date} date, 'Date instance for formatting'
            * @syntax      : dateFormatting(new Date(0), '{YY}-{MM}-{DD}'); // '1970-01-01'
            * @return      : return, ({type} name, description) : {string} str, 'formatted string'
            */

           /* CODE */ // comments for a single line, locates at the end of the line.

           // comments for multi-line code, wrapped with two lines of single-line comments and '{}' {
               /* CODE */
               /* CODE */
           // }
    // }

    /* CODE */

    /*
     * TODO: something to do later
     */

    /*
     * FIXME: something to fix in the future
     */
```

## naming

### files

#### js
```bash
    camel case;
    start with lower/UPPER case when it is a normal/Class file;
    all UPPER case when it is for constant;
```

### variables

#### js
```bash
    camel case;
    start with lower/UPPER case when it is a normal/Class variable;
    all UPPER case when it is a constant;
```

## style

### principle 1: jsHint
### principle 2: snippets
### principle 3: do NOT use these:
```bash
    goto
    eval
    while(true)
    switch(true)
```
