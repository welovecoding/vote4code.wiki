## Error 
**google.appengine.api.datastore_errors.BadValueError**

BadValueError: Entity has uninitialized properties

## Solution 
 Run `gulp flush` or visit your local database (http://localhost:8081) and edit the corrupt entities

## Safe deployments

```bash
gulp reset
yarn
gulp deploy --project=vote4code
```