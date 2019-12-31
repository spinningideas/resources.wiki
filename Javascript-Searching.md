If have an array of objects, and you need to find some specific object inside this array based on some property of the object. There are A LOT of ways of achieving this - below are some approaches that can be used.

# Vanilla JavaScript

## Example Data

```
var objArray = [
    { id: 0, name: 'Object 0', otherProp: 321 },
    { id: 1, name: 'O1', otherProp: 648 },
    { id: 2, name: 'Another Object', otherProp: 850 },
    { id: 3, name: 'Almost There', otherProp: 46 },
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

