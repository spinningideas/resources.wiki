
## Process Management

- https://stackoverflow.com/questions/14790910/stop-all-instances-of-node-js-server

```
cmd "/C TASKKILL /IM node.exe /F"
```

```
bash -c "pkill -f 'node.*server.js'"
```

## Typescript

- https://brianflove.com/2017/03/22/express-cors-typescript/