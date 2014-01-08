Moon Rbac use DDD Pattern, it support the menu,role,user and permission
it provide some base class to do some generic things.

## generic Class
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
The <code>get</code> method is for fetch domain object from the [[domain cache]], if not existed in the cache, then would call <code>load</code> to fetch and add into cache with domain model key

#### ModelLoader
This interface use to fetch the domain when not exist in cache. Must implement the <code>loadModel</code> method, In Moon,it can just direct call the <code>BaseService.load()</code> . In Moon, the domain service also can be treated as the domain loader, so the domain service should be implement the <code>ModelLoader</code> interface.

#### [BaseRepository<T>](https://github.com/AntStudio/moon/blob/master/src/main/java/org/antstudio/rbac/repository/BaseRepository.java)

BaseRepository provide some common method for domain repository.contains:

```
public T get(Long id);
	
public Long save(T domain);
	
public Long update(T domain,String...columns);
	
public Long delete(Long id);
```
If a doamin repository extend this, there no need anything in java code side. Only need add the correspondence sql statement in the mybatis mapper.
In Moon,All the repositories extend from BaseRepository

## Code Structure
For one domain,Moon has follow things,which in ddd+cqrs pattern. developer can change to any pattern when use moon ,there just the default pattern in Moon.there should has follow things:

#### Domain Class
* In this class,should contains the properties which belong to current domain. 
* should annotated with @Model, so that the domain container would recognize them
* should extends from <code>BaseDomain</code>(What we talk above)

#### Domain Event
* should annotated with <code>@Introduce("message")</code>
* define the event message sender method.which should annotated with <code>@Send(topic)</code>, eg:
```
@Send("user/get")
public DomainMessage getUser(Long id){
    return new DomainMessage(id);
}
```

#### Domain Event Handler
* the handler method should be annotated with <code>@OnEvent(topic)</code>, there the topic should be same with the corresponding topic which send by Event/Role with <code>@Send</code>
* Event Handler should be a instance which managed by spring container.so should be annotated with <code>@Component</code>

#### Domain Service
* In Moon,Domain Service should implement the <code>ModelLoader</code> . so that the service can be treated as domain loader
* Domain Service should extend from the BaseService. and make the <code>get(id)</code> method with annation <code>@OnEvent(xxx/get)</code> .(sometimes,one domain object may need get another domain object, so send an event to get,each domain service should handle this topic message)

#### Domain Repository
* should be annotated with <code>@Repository</code>
* should extend from <code>BaseRepository<T></code> .(the T should be the domain class)
* There no need any imlement for domain Repository interface. the MyBatis would auto do these works.

#### Mybatis Mapper
* Mapper contains a serious of sql statement that used by repository to persistent data
* Each sql block should has a id property,which should be same with the caller method name. For More about MyBatis,look [here](http://mybatis.github.io/mybatis-3/zh/index.html)