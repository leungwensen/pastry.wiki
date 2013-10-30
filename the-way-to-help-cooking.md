### how to setup your kitchen:

first, you need a copy of recipe and materials：

    $ git clone https://github.com/leungwensen/pastry.git

then the cooker:

    $ cd /path/to/pastry
    $ npm install

notice that, in package.json > devDependencies, you can find:

    "pastry" : "~0.0.2",

yes, `to cook a pastry, you need a pastry`.

### where to place the unpacked pastry you just made?

    $ cd /path/to/pastry
    $ ls js/
    $ ls scss/

as you see, you would want to name your new pastry like this: `js/pastry.xxx.js` or `scss/pastry.xxx.scss`.

### try first by yourself before sharing!

of course you do not want to poison others, so you must insure the safety. Check the quality control of pastry here:

    $ cd /path/to/pastry
    $ ls spec/

After you write your testing scripts, so just eat them!

    $ grunt

after that, please commit and send me pull requests!

### Some things you may want to know.

#### branches

more on this topic: [A successful Git branching model](http://nvie.com/posts/a-successful-git-branching-model/)

* `master`

    you only do merging here,  
    and most of the time, you should only merge from `bugfix.<ISSUE_NAME>` and `dev`. for release, use `git tag -a <VERSION_NAME> -m 'comments'` to add one tag here.

* `dev`

    the branch for development.  
    merges from `feature.<FEATURE_NAME>`, and `bugfix.<ISSUE_NAME>`, merges into `release.<VERSION_NUMBER>`.

* `feature.<FEATURE_NAME>`

    feature developing branches.  
    checkout from `develop`, and merge into `develop`.

* `bugfix.<ISSUE_NAME>`

    bug fixing branches.  
    checkout from `master`, when bug fixing is done, merge into `master` and tag it.  

* `resource`

    branch for managing resources.  
    checkout from `master`, merge into all branches if needed.

enjoy your cooking!