
## MultiTenancy

### Setup

1. Multi-tenancy refers to an architecture in which a single instance of a software application serves multiple tenants.

2. The idea of implementing multi-tenancy with Spring Data JPA is routing data sources at runtime based on the current tenant identifier. 

3. This can be achieved with AbstractRoutingDatasource, which dynamically determines the actual DataSource based on the current tenant.

4. The AbstractRoutingDataSource routes getConnection calls to one of the various target DataSources based on a lookup key, which is usually determined through some thread-bound transaction context.

```
public class MultitenantDataSource extends AbstractRoutingDataSource {

    @Override
    protected String determineCurrentLookupKey() {
        return TenantContext.getCurrentTenant();
    }
}
```

5. we create a TenantContext class for storing the current tenant in each request

public class TenantContext {

    private static final ThreadLocal<String> CURRENT_TENANT = new ThreadLocal<>();

    public static String getCurrentTenant() {
        return CURRENT_TENANT.get();
    }

    public static void setCurrentTenant(String tenant) {
        CURRENT_TENANT.set(tenant);
    }
}


6. We use a ThreadLocal object for keeping the tenant ID for the current request. Also, we use the set method to store the tenant ID and the get() method to retrieve it.


7. When we perform any tenant operation, we need to set the tenant ID in a Filter or Interceptor before hitting controller endpoints.

```
 public void doFilter(ServletRequest request, ServletResponse response,
                         FilterChain chain) {

        HttpServletRequest req = (HttpServletRequest) request;
        String tenantName = req.getHeader("tenant");
        TenantContext.setCurrentTenant(tenantName);

        try {
            chain.doFilter(request, response);
        } finally {
            TenantContext.setCurrentTenant("");
        }
    }
```

 8. Here we implement multi-tenancy based on a Database per Tenant. We require multiple databases, so we need to declare multiple data sources in the Spring Boot application or configure the data sources in separate tenant files. 

```
public DataSource dataSource() {
        Map<Object, Object> resolvedDataSources = new HashMap<>();
        List<Map<String, String>> config = getConfig();

        for (Map<String, String> dbConfig : config) {
            DataSourceBuilder dataSourceBuilder = DataSourceBuilder.create();
            String tenantId = dbConfig.get("name");

            dataSourceBuilder.driverClassName(dbConfig.get("datasource.driver-class-name"));
            dataSourceBuilder.username(dbConfig.get("datasource.username"));
            dataSourceBuilder.password(dbConfig.get("datasource.password"));
            dataSourceBuilder.url(dbConfig.get("datasource.url"));
            resolvedDataSources.put(tenantId, dataSourceBuilder.build());
        }

        AbstractRoutingDataSource dataSource = new MultitenantDataSource();
        dataSource.setDefaultTargetDataSource(resolvedDataSources.get(defaultTenant));
        dataSource.setTargetDataSources(resolvedDataSources);

        dataSource.afterPropertiesSet();
        return dataSource;
    }

```
 9. We create the MultitenantConfiguration class to read the tenant’s data and create DataSource using the DataSourceBuilder class. Also, we set DataSources in the AbstractRoutingDataSource class and the setup is ready now



  <img width="292" alt="DataBase per tenant model" src="https://github.com/sowbharni-05/kc-hackacthon/assets/85208599/9ed683e0-53bd-4f3f-879b-3985423cda9b">

DataBase per tenant model

### tenant-api service config

```lua
server {
    listen              443 ssl http2	;
    server_name         tenant1.api.banfico.local;
    ..

    location / {

        proxy_busy_buffers_size   512k;
        proxy_buffers   4 512k;
        proxy_buffer_size   256k;

        proxy_set_header tenant tenant1;
```

#### Sequence Diagram 

<img width="1106" alt="image" src="https://github.com/sowbharni-05/kc-hackacthon/assets/85208599/b31e91be-3ce2-4dfa-b725-3175c1981aff">


