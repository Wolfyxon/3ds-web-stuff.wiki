# Basics
Libraries are scripts that contain useful functions that can be called in other scripts when that library is imported.

## Importing
Libraries are located in the `scripts/lib` directory.

First import the library script **before your script**
```html
<script src="../../scripts/lib/libraryName.js" type="text/javascript"></script>
```
Then add
```js
depend("libraryName");
```
On the top of your script to ensure the library is loaded (and throw an error otherwise).

### Example
```html
<script src="../../scripts/lib/gameBase.js" type="text/javascript"></script>
<script src="myCoolGame.js" type="text/javascript"></script>
```
```js
depend("gameBase");

const deg = 90;
const rad = deg2rad(deg); // deg2rad() is a gameBase function that converts degrees to radians

console.log(deg + " degrees is " + rad + " radians");

```

# Creating your own libraries
To create your own library, create a script in the `scripts/lib` directory. Put this code on top containing the library's name:
```js
libName("myCoolLibrary");
```
If your library requires other libraries, use `depend()` (it won't import them, but will show an error telling the user that those dependencies are not loaded)
```js
libName("myCoolLibrary");
depend("gameBase");
depend("net");
```

Then you can put functions and variables in your library and they will be accessible from scripts using it.