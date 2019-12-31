If have an array of objects, and you need to find some specific object inside this array based on some property of the object. There are A LOT of ways of achieving this - below are some approaches that can be used.

# Vanilla JavaScript

## Example Data

```
var objArray = [
    { id: 0, name: 'Any Value', otherProp: 321 },
    { id: 1, name: 'Big value', otherProp: 623},
    { id: 2, name: 'Small Object', otherProp: 850 },
    { id: 3, name: 'Smaller Value', otherProp: 33},
    { id: 4, name: 'Last Obj', otherProp: 1233 }
];
```

## Implementation

```
function findObjectByKey(array, key, value) {
    for (var i = 0; i < array.length; i++) {
        if (array[i][key] === value) {
            return array[i];
        }
    }
    return null;
}
```

## Usage

```
var obj = findObjectByKey(objArray, 'id', 3);
```

