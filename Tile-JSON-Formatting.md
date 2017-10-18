With beta-0.5 came the ability to add and/or remove tiles through a JSON input.  
The tile array editor can be toggled by pressing `w`.    
  
This is an empty tile array:  
```javascript
[
    [

    ]
]
```
  
To add a tile, add an array element:  
```javascript
[
    [
        "example element"
    ]
]
```
  
Multiple elements require commas:
```javascript
[
    [
        "one element",
        "two element"
    ]
]
```
  
Elements can be repeated:
```javascript
[
    [
        "element",
        "element",
        "element",
        "element",
        "element"
    ]
]
```
  
To easily make multiple of the same element:
```javascript
[
    [
        ["repeated element", numberOfTimesToRepeat]
    ]
]
```
  
This array will result in 5 tiles that say `hi`, 2 that say `hello`, and one that says `world`:
```javascript
[
    [
        ["hi", 5],
        "hello",
        "hello",
        "world"
    ]
]
```
