rAPIdo provides a convenient way for Rest API definition. This is done using a DSL which is 
used for API code generation targeting languages like Python, Scala, ...

### Example: OpenStack Keystone

#### Specification

In the following example we specify the keystone authentication service defined in 
OpenStack.

```
type Authentication = { auth:{ passwordCredentials: { username:string, password:string }, tenantName:string? } }
type Token = { access:{ token: { issued_at:string, expires:string, id:string } } }
type Error = { error:{ code:int, title:string, message:string } }

type AuthToken = { 'X-Auth-Token':string }
type Endpoints = { endpoints:{ name:string, adminURL:string }* }
type Users = { users: { name: string }* }

service keystone {
    authenticate: Authentication => Token or Error = POST BODY[Authentication]
 }

service keystoneClient {
    endpoints: => Endpoints or Error = GET[tokens/<access.token.id>/endpoints] HEADER[AuthToken]
    tenants: => Tenants or Error = GET[tenants] HEADER[AuthToken]
 }

route keystone [v2.0/tokens]
route keystoneClient(token:Token, authToken: AuthToken) [v2.0]

client openStackRest provides keystone, keystoneClient
```

#### Generation

Once this definition is available we can generate the corresponding API in Python for example.

``` shell
$ scala rapido_2.10-0.1.0.jar --lang python --api keystone.spec --out openStack.py
...
```

#### Using the API

``` python
from openStack import *

api = openStackRest("myhost:5000")
keystone = api.keystone()

auth = Authentication().username('myself').password('mypass').tenantName("mytenant")
token = Token(keystone.authenticate(auth))

keystoneClient = api.keystoneClient(token, AuthToken().X_Auth_Token(token.id()))

endpoints = keystoneClient.endpoints()

print "Endpoints:"
for endpoint in endpoints['endpoints']:
    print("  " + endpoint['name'] + " => " + endpoint['adminURL'])
print

tenants = keystoneClient.tenants()

print "Tenants:"
for tenant in tenants['tenants']:
    print("  " + tenant['name'] + " => " + tenant['id'])
print
```