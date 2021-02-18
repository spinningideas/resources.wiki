# Rules For Hooks

# Types of Hooks

## State Hooks

### Local state: useState

#### Declare state 

```
const [name, setValue] = useState ('defaultvalue')
```

#### Update state 

```
setValue ('upatedvalue')
// or
setValue ((value) => value)
```

```
const [value, setValue] = useState (
// Evaluated only at first rendering
() => computeValue ()
,[])
```

## Component Lifecycle Hooks

### useEffect

```
useEffect (() => {
  makeHttpRequest()
}, [])
```

```
useEffect (() => {
  makeHttpRequest(value)
}, [value])
```

```
useEffect (() => {
let timeout = setTimeout (makeHttpRequest, 5000 )
return () => clearTimeout (timeout)
}, [])
```
