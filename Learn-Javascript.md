# Write to console
```js
console.log("Hello World!");
```

# Statements
```js
var a, b, c;
var d = 5;
var e = 6;
var f = d + e;

var g = "Gee wiz";
```

# Operations
```js
var h = (5 + 6) * 10;
var i = "I " + "am" + " holsh";
```
# Comments
```js
// This is a comment
/* This is a block

comment 
*/
```

# Object
```js
var car = {color: "black", size: 10};
car.size = 10
car.color = "black"
```
# Function
```js
function name(parameter1, parameter2, parameter3){
// Inner execution block
}
function addnum(e, d){
	return e + d;
}
```
# Call function:
```js
addnum(5, 10);
// returns: 15
```

## Source
[W3Schools](https://www.w3schools.com/js/js_strings.asp)

# Escape character
```js
var str = "String with \"big\" problems";
var std = 'Another example of it\'s issues';
```
# Escape sequences
```js
// \b - Backspace
// \f - Form feed
// \n - New line
// \r - Carriage return
// \t - Horizontal tab
// \v - Vertical tab
```

# String methods
```js
var txt = "sfhbsj";
var len = txt.length;
```

# Find index of occurance
```js
var ste = "needle in this";
var pos = ste.indexOf("needle");

var elem = document.getElementById('element');
var elem = document.querySelector('#itemId');
var elem = document.querySelector('.itemClass');
```

# Modifying the DOM (Document Object Model)
```js
const body = document.body;
const d = document.createElement("div");
d.innerText = "Hi";
d.textContent = "Hello World";
d.innerHTML = "<h1>HI</h1>";
d.title = "Title";
d.dataset.textName = "Test Data Attr";
d.classList.toggle("class1", true);
body.append(d);
```