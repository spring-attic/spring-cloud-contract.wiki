# Spring Cloud Contract 1.0.0 M2 Release Notes

For changes in earlier milestones, please refer to:

[v1.0.0.M1](https://github.com/spring-cloud/spring-cloud-contract/milestone/1?closed=1)

## Upgrading from Spring Cloud Contract 1.0.0 M1

### Stubs configuration in YAML

With [this feature](https://github.com/spring-cloud/spring-cloud-contract/issues/46) the `@AutoConfigureStubRunner` annotation can pass additional information. Example

```
@RunWith(SpringRunner.class)
@SpringBootTest
@AutoConfigureStubRunner(ids = {"com.example:http-server-dsl:+:stubs:8080"}, workOffline = true)
public class LoanApplicationServiceTests {
```

What needs to be migrated when going from M1 -> M2 are the property values. We used to have the subproperty `stubs` in the props:

```yaml
stubrunner.stubs:
    ids: 'com.example:http-server-dsl:+:stubs:8080'		    
    repositoryRoot: http://repo.spring.io/libs-snapshot
```

Now this subproperty is removed

```yaml
stubrunner:
    ids: 'com.example:http-server-dsl:+:stubs:8080'		    
    repositoryRoot: http://repo.spring.io/libs-snapshot
```

So *wherever you have the property `stubrunner.stubs` you have to migrate it to `stubrunner`.