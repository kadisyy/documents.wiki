## spring data 

### spring data jpa

> Features
* CRUD operations for simple aggregates with customizable NamingStrategy.
`
@Configuration
public class DataJdbcConfiguration extends AbstractJdbcConfiguration {

    @Bean
    public NamingStrategy namingStrategy() {
        return new NamingStrategy() {
            @Override
            public String getColumnName(RelationalPersistentProperty property) {
                Assert.notNull(property, "Property must not be null.");
                // 将列名原样返回就好 
                return property.getName();
            }
        };
    }

}
`

* Support for @Query annotations.
* Support for MyBatis queries.
* Events.
* JavaConfig based repository configuration by introducing @EnableJdbcRepositories`
