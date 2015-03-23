# Examples

```javascript
// Get a list of organizations.
ridb.organizations.details(null, {limit: 5}, function(error, response){
        console.log(JSON.stringify(response));
});
```
```javascript
// Get a specific organization.
ridb.organizations.details(163, {}, function(error, response){
        console.log(JSON.stringify(response));
});
```

```javascript
// Get a list of recreation areas for an organization
ridb.organizations.recAreas(206, null, {limit: 5}, function(error, response){
        console.log(JSON.stringify(response));
});
```

```javascript
// Get a list of facilities for an organization.
ridb.organizations.facilities(206, null, {limit: 5}, function(error, response){
        console.log(JSON.stringify(response));
});
```

```javascript
// Get the details of a specific facility for an organization.
ridb.organizations.facilities(206, 210635, {}, function(error, response){
        console.log(JSON.stringify(response));
});
```