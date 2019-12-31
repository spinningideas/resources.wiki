If you have an array of objects and you need to find some specific objects inside this array based on some property of the object. There are A LOT of ways of achieving this - below are some approaches that can be used.

# Vanilla JavaScript

## Example Data

```
var data = [
    { id: 0, name: 'Any Value', otherProp: 321 },
    { id: 1, name: 'Big value', otherProp: 623},
    { id: 2, name: 'Small Object', otherProp: 850 },
    { id: 3, name: 'Smaller Value', otherProp: 33},
    { id: 4, name: 'Last Obj', otherProp: 1233 }
];
```

## Simple Implementation (using single property "key")

```
function findObjectByKey(data, key, value) {
    for (var i = 0; i < data.length; i++) {
        if (data[i][key] === value) {
            return data[i];
        }
    }
    return null;
}
```

## Usage

```
let results = findObjectByKey(data, 'id', 3);
```
OR

```
let results = findObjectByKey(data, 'name', 'Obj');
```

## More Advanced Implementation (using array of searchable property "keys")

```
					results.push(data[i]);
					}			
				}
			} 
		}
		// paginate
		return [...(results.filter((value, n) => {
			return (n >= (pageNumber * pageSize)) && (n < ((pageNumber+1) * pageSize))
		}))]
	} else{
		return results;
	}
}
```

