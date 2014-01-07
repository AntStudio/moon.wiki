Moon Rbac use DDD Pattern, it support the menu,role,user and permission
it provide some base class to do some generic things.

#### [BaseDomain](https://github.com/AntStudio/moon/blob/master/src/main/java/org/antstudio/base/domain/BaseDomain.java)


All the Domain should extend from BaseDomain, the BaseDomain provide the domain object save/update/delete operations. All these operations would send correspondence topic message.

For example,for the User domain. if the User domain extend from BaseDomain. the BaseDomain would send follow topic messages:

```
topic            | operation 
------------------------------
user/save        | save
------------------------------
user/update      | update
------------------------------
user/delete      | delete
------------------------------
    
```

Note:there default use class name (first lower case) and operation as topic
#### [BaseEventHandler](https://github.com/AntStudio/moon/blob/master/src/main/java/org/antstudio/base/domain/eventhandler/BaseEventHandler.java)

BaseEventHandler would register the handler for the topic what basedomain send(save/update/delete), the EventHandler of domain should extend this class and override the save/update/delete method.

Example: reference the [User Domain](https://github.com/AntStudio/moon/blob/master/src/main/java/org/antstudio/rbac/domain/User.java)

#### [BaseService<T>](https://github.com/AntStudio/moon/blob/master/src/main/java/org/antstudio/rbac/service/BaseService.java)

BaseService provide two methods:
```
public T get(Long id);

public T load(Long id);
        
```
The _get_ method is for fetch domain object from the [[domain cache]], if not existed in the cache, then would call _load_ to fetch and add into cache with domain model key

#### ModelLoader
This interface use to fetch the domain when not exist in cache. Must implement the _loadModel_ method, In Moon,it can just direct call the <code>BaseService.load()</code>