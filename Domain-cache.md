Moon provide Domain object cache, use the Encache to support.the domain object in cache would always live util the cache size is full. at this time,would remove the domain which not maximum time use. For the developer,can use the Domain cache by:
```
@Resource
private ModelContainer modelContainer;
```