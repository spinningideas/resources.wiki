# Rules For Hooks

### Only can be used in functional components

### Must be declared very top of component (on first lines)

### Cannot return from component return before any hook definition

### Name of hook must start with "use"

### Cannot have "if" statements in around hook execution (must always execute or use hook and not do so conditionally)

# Types of Hooks

## State Hooks

### Local component state: useState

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

Use for initializing state based on whether component has loaded

### useEffect

#### Execute only once (due to empty dependency array)

```
useEffect (() => {
  makeHttpRequest()
}, [])
```

#### Execute only if value of "foo" changes (due to "foo" being in the dependency array)

```
useEffect (() => {
  makeHttpRequest(foo)
}, [foo])
```

#### Cleanup after execution (due to use of return of "clearTimeout" which will handle removing the timeout and thus clean it up)

```
useEffect (() => {
  let timeout = setTimeout (makeHttpRequest, 5000 )
  return () => clearTimeout (timeout)
}, [])
```
