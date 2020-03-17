# `Registry.init` 

function used to initialize internal registry. It : 
 - Defaults all request to have header `'Content-Type' : 'application/vnd.schemaregistry.v1+json'`
 - Builds ( Polyfill ) endpoint builders 
   - byId
   - allVersions
   - byVersion

```javascript
Registry.init = function(){
 // logic
};
```

## `Registry.endpoints.byId`
function that build uri to fetch a schema by id
```javascript
 Registry.endpoints.byId = function(id, name, version){
   return 'string-with-${id}'
 };
```

## `Registry.endpoints.allVersions`
function that build uri to fetch all version for a schema
```javascript
 Registry.endpoints.allVersions = function(id, name, version){
   return 'string-with-${name}/versions'
 };
```

## `Registry.endpoints.byVersion`
function that build uri to fetch a schema by version
```javascript
 Registry.endpoints.byVersion = function(id, name, version){
   return 'string-with-${version}'
 };
```

## `Registry.alive`
function use to check if we can touch schema registry
```javascript
Registry.alive = function(){
  return new Promise(function(resolve, reject){
    // logic
  });
};
```

## `Registry.fetchById`
function use to fetch by id
```javascript
Registry.fetchById = function(){
  return new Promise(function(resolve, reject){
    // logic
  });
};
```

## `Registry.fetchVersions`
function use to fetch all versions
```javascript
Registry.fetchVersions = function(){
  return new Promise(function(resolve, reject){
    // logic
  });
};
```

## `Registry.fetchByVersion`
function use to fetch by version
```javascript
Registry.fetchByVersion = function(){
  return new Promise(function(resolve, reject){
    // logic
  });
};
```