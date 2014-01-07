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

#### [BaseEventHandler]