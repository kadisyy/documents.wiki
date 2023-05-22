## spring data 

### spring data jdbc

> Features
* CRUD operations for simple aggregates with customizable NamingStrategy.
<img width="500" alt="image" src="https://github.com/kadisyy/documents/assets/22995928/f3733865-fee4-43a1-8241-a25e7f226e1f">

* Support for @Query annotations.
<img width="500" alt="image" src="https://github.com/kadisyy/documents/assets/22995928/32c5ff54-debe-418b-8d85-734e5143a6d6">

* Support for MyBatis queries.
* Events.
* JavaConfig based repository configuration by introducing @EnableJdbcRepositories`

### spring data jpa

​```
@Repository
public interface UserRepository extends JpaRepository<User,Integer> {

}
​```

* JavaConfig based repository configuration by introducing @EnableJpaRepositories.

* Spring Data JPA包含了一些内置的Repository，实现了一些常用的方法：findone，findall，save等。

