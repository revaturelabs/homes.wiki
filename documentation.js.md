# What?
documentation.js is a documentation generator for JavaScript code. It works with JS comments and tags to produce a formatted document for each JavaScript file. 
# How
1. documentation.js is easy to use. Just install it on your local environment using 
```
    npm install -g documentation
```
   If you don't have npm, you can get it by installing [Node.js](https://nodejs.org/en/download/).
2. Add comments and annotations to your code. 
```
    /**
    * This function adds one to its input
    * @param {number} input any number
    * @returns {number} the original number, plus 1
    * I'm adding more to the comments. 
    */

    function addOne(input){
      return input + 1;
    }
```
The sample code shows the @param and @returns tags, which are used to add information about a function.

