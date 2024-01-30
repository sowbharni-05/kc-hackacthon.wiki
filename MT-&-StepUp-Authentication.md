
## MultiTenancy
### Setup

1. Multi-tenancy refers to an architecture in which a single instance of a software application serves multiple tenants.

2. The idea of implementing multi-tenancy with Spring Data JPA is routing data sources at runtime based on the current tenant identifier. 

3. This can be achieved with AbstractRoutingDatasource, which dynamically determines the actual DataSource based on the current tenant.

4. The AbstractRoutingDataSource routes getConnection calls to one of the various target DataSources based on a lookup key, which is usually determined through some thread-bound transaction context. and So, we create a TenantContext class for storing the current tenant in each request

```
public class MultitenantDataSource extends AbstractRoutingDataSource {

    @Override
    protected String determineCurrentLookupKey() {
        return TenantContext.getCurrentTenant();
    }
}
```
5. We use a ThreadLocal object for keeping the tenant ID for the current request. Also, we use the set method to store the tenant ID and the get() method to retrieve it.

6. When we perform any tenant operation, we need to set the tenant ID in a Filter or Interceptor before hitting controller endpoints.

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

 7. Here we implement multi-tenancy based on a Database per Tenant. We require multiple databases, so we need to declare multiple data sources in the Spring Boot application or configure the data sources in separate tenant files. 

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
 8. We create the MultitenantConfiguration class to read the tenant’s data and create DataSource using the DataSourceBuilder class. Also, we set DataSources in the AbstractRoutingDataSource class and the setup is ready now



  <img width="292" alt="DataBase per tenant model" src="https://github.com/sowbharni-05/kc-hackacthon/assets/85208599/9ed683e0-53bd-4f3f-879b-3985423cda9b">

DataBase per tenant model


### Execution

 Tenant filter checks for the Tenant-ID header and the extracted tenant header value is added to the thread object, based on the thread object tenant, the payment resource is being processed and saved to the respective tenant data source created


## StepUp Authentication

- With step-up authentication, Web Applications or APIs that allow access to different types of resources can require users to authenticate with a stronger authentication mechanism to access sensitive resources.


- An Authentication Context Class (acr claim) specifies a set of business rules that authentications are being requested to be satisfied. ACR is referred to as the level of assurance (LoA) or Authenticator Assurance Level (AAL).

### Setup

- Create a new client
<img width="1425" alt="New Client created" src="https://github.com/sowbharni-05/kc-hackacthon/assets/85208599/5a0d75a9-76c9-428c-ab4a-b47759913857">

 
- Add ACR mapping as (Clients > Advance Settings > ACR to Level of Authentication Mapping)

<img width="695" alt="ACR to Level of Authentication Mapping" src="https://github.com/sowbharni-05/kc-hackacthon/assets/85208599/7a47a6b4-9309-40cb-8bf3-376057e3f16c">


Authentication Context Class Reference (ACR) value is mapped to which Level of Authentication (LoA). The acr claim will be included in the access token and ID token.

- Enable client authentication and Authorization

- Create a new browser flow with Condition - Level Of Authentication based on Acr values as 

<img width="1346" alt="image" src="https://github.com/sowbharni-05/kc-hackacthon/assets/85208599/c672813b-daf1-4d6a-9b62-efa5f7021bbe">


- Override the newly created browser flow to the new client

<img width="742" alt="image" src="https://github.com/sowbharni-05/kc-hackacthon/assets/85208599/ec3f3850-2693-432e-9524-6acf390f0f17">

- Add Payment process validation in the js file Keycloak custom provider
- Create a new resource (Clients > Select Client > Authorization > Resource > Create Resource)
- Enable the JS policy created in the code with the name 
(Clients > Select Client > Authorization > Policies > Create client policy > Select policy)
```
print("----POLICY CHECK----");
var context = $evaluation.getContext();
var contextAttributes =context.getAttributes();
var amount = contextAttributes.getValue('amount').asInt(0);
if(amount > 5000) {
    print("AMOUNT GREATER THEN 5000");
    $evaluation.deny();
}
else {
    print(context.getIdentity().getAttributes().getValue('acr').asString(0));
    if(amount <1000)
    {
        if(context.getIdentity().getAttributes().getValue('acr').asString(0)=='acr1')
        {
           print("AMOUNT LESS THEN 5000 AND ACR LEVEL IS VALID");
           $evaluation.grant();
        }
    }
else
{
    if(context.getIdentity().getAttributes().getValue('acr').asString(0)=='acr2')
        {
           print("AMOUNT LESS THEN 5000 AND ACR LEVEL IS VALID");
           $evaluation.grant();
        }
        else
        {
             print("AMOUNT LESS THEN 5000 AND ACR LEVEL IS NOT VALID");
             $evaluation.deny();
        }
}
}
```
- Create permission for the creation of resource and policy 
(Clients > Select Client > Authorization > Permissions > Create Permission > Create Resource Based Permission)

<img width="1416" alt="image" src="https://github.com/sowbharni-05/kc-hackacthon/assets/85208599/70e80752-07ff-4d2b-95d4-00cc66695b4e">

- Create acr introspection policy in lua script and enable the policy in tenant1 and tenant2 API 

### Execution

- When the user requests post-payment resources, introspect the token and acr values, validate the js policy created to process payment 


### Sequence

<img width="952" alt="image" src="https://github.com/sowbharni-05/kc-hackacthon/assets/85208599/46b2653c-504a-4e79-94b8-8a7dc35630ea">


