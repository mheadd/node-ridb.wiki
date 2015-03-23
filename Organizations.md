## Examples

### Get a list of organizations
```javascript
ridb.organizations.details(null, {limit: 5}, function(error, response){
        console.log(JSON.stringify(response));
});
```
### Get a specific organization
```javascript
ridb.organizations.details(163, {}, function(error, response){
        console.log(JSON.stringify(response));
});
```

### Get a list of recreation areas for an organization
```javascript
ridb.organizations.recAreas(206, null, {limit: 5}, function(error, response){
        console.log(JSON.stringify(response));
});
```

### Get a list of facilities for an organization
```javascript
ridb.organizations.facilities(206, null, {limit: 5}, function(error, response){
        console.log(JSON.stringify(response));
});
```

### Get the details of a specific facility for an organization
```javascript
ridb.organizations.facilities(206, 210635, {}, function(error, response){
        console.log(JSON.stringify(response));
});
```