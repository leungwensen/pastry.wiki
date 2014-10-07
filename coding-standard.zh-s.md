# 编码规范

## 目录结构
```bash
    ./Gruntfile.js -- gruntjs配置文件
    ./README.md    -- readme文件
    ./benchmark/   -- 性能测试
    ./bin/         -- 脚本集
    ./demo/        -- demo集
    ./dist/        -- 构建中间产物(用于测试、性能测试、debug)
    ./doc/         -- 文档
    ./package.json -- npm配置文档
    ./release/     -- 发布
    ./src/         -- 源代码
    ./test/        -- 测试代码
```

## 注释

### js
```bash
sample.js:

    /* jshint es5: false, unused: true, strict: true, undef: true */
    /*
     * @author      : 作者
     * @date        : 2014-04-26
     * @description : 文件域注释, 在所有代码之前
     * @reference   : 可以是某篇博客的链接、ES5标准的某个细则等
     */

    /* CODE */

    // function dateFormatting (date) {
        /*
         * @description : 函数域注释，在函数内部上下文的顶端
         * @param       : {Date} date, '待格式化的日期对象'
         * @syntax      : dateFormatting(new Date(0), '{YY}-{MM}-{DD}'); // '1970-01-01'
         * @return      : 返回值, {string} str, '格式化结果字符串'
         */

        /* CODE */ // 单行注释,在行末

        // 多行注释，由单行注释和花括号组成 {
            /* CODE */
            /* CODE */
        // }
    // }

    /* CODE */

    /*
     * TODO: 未完成事项
     */

    /*
     * FIXME: 待修正事项
     */
```

## 命名

### 文件命名

#### js
```bash
    驼峰式;
    普通文件以小写开头，类文件以大写开头;
    常量定义文件全大写;
```

### 变量命名

#### js
```bash
    驼峰式;
    普通变量以小写开头，类变量以大写开头;
    常量定义变量全大写;
```

## 风格和规范

### 原则一：以jsHint为准
### 原则二：以snippets定义为准
### 原则三：尽量避免以下用法
```bash
    goto
    eval
    while(true)
    switch(true)
```
