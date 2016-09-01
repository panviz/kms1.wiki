## Production
```
cp ./server/config_example.json ./server/config.json
```
Edit config file
```
export NODE_ENV=PRODUCTION
gulp build
gulp start
```

## Development
Run this for first installation only one
```
gulp build
```
Run to start development server
```
gulp watch
```
## Run tests
```
NODE_ENV=TEST gulp test
```
