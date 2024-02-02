## StepUp Authentication  
- With step-up authentication, Web Applications or APIs that allow access to different types of resources can require users to authenticate with a stronger authentication mechanism to access sensitive resources. 
 
 - An Authentication Context Class (acr claim) specifies a set of business rules that authentications are being requested to be satisfied. ACR is referred to as the level of assurance (LoA) or Authenticator Assurance Level (AAL). 

 ### Setup  

- Create a new client 
<img width="1425" alt="New Client created" src="https://github.com/sowbharni-05/kc-hackacthon/assets/85208599/5a0d75a9-76c9-428c-ab4a-b47759913857">  
  
- Add ACR mapping as (Clients > Advance Settings > ACR to Level of Authentication Mapping)  

<img width="695" alt="ACR to Level of Authentication Mapping" src="https://github.com/sowbharni-05/kc-hackacthon/assets/85208599/7a47a6b4-9309-40cb-8bf3-376057e3f16c">  
 
Authentication Context Class Reference (ACR) value is mapped to which Level of Assurance (LoA). 

The ACR claim will be included in the access token and ID token.  

- Enable client authentication and Authorization  

- Create a new browser flow with level of authentication 

- Level Of Authentication based on Acr values as can be made as
  
<img width="1346" alt="image" src="https://github.com/sowbharni-05/kc-hackacthon/assets/85208599/c672813b-daf1-4d6a-9b62-efa5f7021bbe">  
 
- Override the newly created browser flow to the new client  

<img width="742" alt="image" src="https://github.com/sowbharni-05/kc-hackacthon/assets/85208599/ec3f3850-2693-432e-9524-6acf390f0f17">  

- Implement Payment process validation in the js file Keycloak custom provider 

- Create a new resource (Clients > Select Client > Authorization > Resource > Create Resource) 

- Enable the JS policy created in the code with the name 
 
(Clients > Select Client > Authorization > Policies > Create client policy > Select policy) 

``` print("----POLICY CHECK----");
var context = $evaluation.getContext();
var contextAttributes =context.getAttributes();
print("-------------");
var amount = contextAttributes.getValue('amount').asInt(0);
print("amount is:");
print(typeof amount);
print(amount);
if(amount > 5000) {
    print("AMOUNT GREATER THEN 5000, TRANSACTION REJECTED");
    $evaluation.deny();
}
else {
    print(context.getIdentity().getAttributes().getValue('acr').asString(0));
    if(amount >=1000 && amount <= 5000)
    {
        if(context.getIdentity().getAttributes().getValue('acr').asString(0)=='aal2')
        {
           print("AMOUNT IS BETWEEN 1000-5000 AND ACR LEVEL IS VALID");
           $evaluation.grant();
        }

        else
        {
            print("AMOUNT BETWEEN 1000-5000 AND ACR LEVEL IS NOT VALID");
                     $evaluation.deny();
        }
    }
else
{
    print("AMOUNT LESS THEN 1000 AND ACR LEVEL IS VALID");
    $evaluation.grant();
   }
}
``` 
- Create permission for the creation of resource and policy  
(Clients > Select Client > Authorization > Permissions > Create Permission > Create Resource Based Permission)  

<img width="1416" alt="image" src="https://github.com/sowbharni-05/kc-hackacthon/assets/85208599/70e80752-07ff-4d2b-95d4-00cc66695b4e">  

- Create acr introspection policy in lua script and enable the policy in tenant1 and tenant2 API   

### Execution  

- When the user requests post-payment resources, introspect the token and acr values, validate the js policy configured to process payment    

### Sequence 

<img width="619" alt="image" src="https://github.com/sowbharni-05/kc-hackacthon/assets/85208599/70df33d9-a58d-46e4-b9ed-12603cddb78c">



- Policy Enforcement Point(PEP) - enforce authorization decisions at the resource server 
- Policy Administration Point(PAP) - a set of UIs based on the Keycloak Administration Console to manage resource servers, resources, scopes, permissions, and policies
- Policy Decision Point (PDP)- authorization requests are sent and policies are evaluated accordingly with the requested permissions

