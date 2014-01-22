rAPIdo provides a convenient way for Rest API definition. This is done using a DSL which is 
used for API code generation targeting languages like Python, Scala, ...

### Example: OpenStack Keystone

#### Specification

In the following example we specify the keystone authentication service defined in 
OpenStack.

```
type Authentication = { 
   auth:{ 
      passwordCredentials: { 
         @set username:string, 
         @set password:string 
      }, 
      @set tenantName:string? 
   }
}

type Token = { 
   access:{ 
      token: { 
         issued_at:string, 
         expires:string, 
         id:string 
      } 
   },
   virtual 'X-Auth-Token' = [<access.token.id>]
}

type AuthToken = { 'X-Auth-Token':string }
type Error = { error:{ code:int, title:string, message:string } }

type Endpoints = { @get(values) endpoints:{ name:string, adminURL:string }* }
type Tenants = { @get(values) tenants: { name: string, id: string }* }

service keystone [v2.0/tokens] {
    authenticate: Authentication => Token or Error = POST BODY[Authentication]
}

service keystoneClient(Token) [v2.0] {
    endpoints: => Endpoints or Error = GET[tokens/<access.token.id>/endpoints] HEADER[AuthToken]
    tenants: => Tenants or Error = GET[tenants] HEADER[AuthToken]
}

client openStackRest provides keystone, keystoneClient
```

#### Generation

Once this definition is available we can generate the corresponding API in Python for example.

``` shell
$ scala rapido_2.10-0.1.0.jar --lang python --api keystone.spec --out openStack.py
...
```

#### Using the API

Finally such API can be used calling authentication and therefore endpoints and tenants
can be easily retrieved. Notice the `AuthToken` is inferred using virtual attribute defined
in the `Token` type definition. 

```python
from openStack import *

api = openStackRest("myhost:5000")
keystone = api.keystone()

auth = Authentication(username='myself', password='bypass', tenantName"mytenant")
token = Token(keystone.authenticate(auth))

keystoneClient = api.keystoneClient(token)

endpoints = Endpoints(keystoneClient.endpoints())

print "Endpoints:"
for endpoint in endpoints.values():
    print "  %s => %s" % (endpoint['name'], endpoint['adminURL'])
print

tenants = Tenants(keystoneClient.tenants())

print "Tenants:"
for tenant in tenants.values():
    print "  %s => %s" % (tenant['name'], tenant['id'])
print
```