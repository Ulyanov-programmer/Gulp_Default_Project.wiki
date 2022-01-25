Working with html here isn't much different from working without gulp, but I have a few things to explain.

Pages are assembled from parts, these parts have the `.htm` extension. If you are going to create a new page, use the `.html` extension.<br>
Portions of the page are connected using the [fileInclude](https://www.npmjs.com/package/gulp-file-include) plugin according to the following template:
<pre>
@@include ('_block.htm', {
// optional parameters like
"optionName": "value",
})
</pre>
For a more complete acquaintance with the work of fileInclude, i invite you [to its page](https://www.npmjs.com/package/gulp-file-include).