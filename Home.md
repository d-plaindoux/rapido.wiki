rAPIdo provides a convenient way for Rest API definition. This is done using a DSL which is 
used for API code generation targeting languages like Python, Scala, ...

### The grammar

```
spec       ::= (typedef | servicedef | clientdef)*

typedef    ::= "type" IDENT "=" object
object     ::= (IDENT | record) (with (IDENT |record))*
record     ::= "{" attributes? "}"
attributes ::= attribute ("," attributes)?
attribute  ::= modifier? attname ":" type
             | "virtual" attname "=" generator
type       ::= object | type "*" | type "?"
attname    ::= IDENT | STRING
modifier   ::= "@" ("get" | "set" | "{" "get" "," "set" "}")?  ("(" IDENT ")")?

generator  ::= "[" ([^<\]]+ | "<" IDENT ("." IDENT)* ">")* "]"

servicedef ::= "service" IDENT ("(" IDENT ("," IDENT)* ")")? generator "{" service* "}"
service    ::= IDENT ":" IDENT? "=>" IDENT ("or IDENT) = directive
directive  ::= ("POST"|"GET"|"PUT"|"DELETE"|STRING) generator? header? params? body?
header     ::= "HEADER" ("[" object "]")? 
params     ::= "PARAMS" ("[" object "]")? 
body       ::= "BODY" ("[" object "]")?

client     ::= "client" IDENT "provides" IDENT ("," IDENT)*
```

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
type Error = { 
    error:{ code:int, title:string, message:string } 
}

type Endpoints = { 
    @get(values) endpoints:{ name:string, adminURL:string }* 
}

type Tenants = { 
    @get(values) tenants: { name: string, id: string }* 
}

service keystone [v2.0/tokens] {
    authenticate: Authentication => Token or Error = POST BODY[Authentication]
}

service keystoneClient(Token) [v2.0] {
    endpoints: => Endpoints or Error = GET[tokens/<access.token.id>/endpoints] HEADER[AuthToken]
    tenants: => Tenants or Error = GET[tenants] HEADER[AuthToken]
}

client openStackRest provides keystone, keystoneClient
```

#### Generation process

Once this definition is available we can generate the corresponding API in `Python` for example.

``` shell
$ java -jar rapido_0.1.0.jar --lang python --api keystone.spec --out openStack
[generate] File ./openStack/core/types.py
[generate] File ./openStack/core/services.py
[generate] File ./openStack/core/__init__.py
[generate] File ./openStack/types.py
[generate] File ./openStack/services.py
[generate] File ./openStack/clients.py
[generate] File ./openStack/__init__.py
```

#### Using the API

Finally such API can be used calling authentication and therefore endpoints and tenants
can be easily retrieved. Notice the `AuthToken` is inferred using virtual attribute defined
in the `Token` type definition. 

```python
from openStack import clients, types

os = clients.openStackRest("myhost:5000")
auth = types.Authentication(username='myself', password='mypass', tenantName"mytenant")
token = os.keystone().authenticate(auth)

keystoneClient = os.keystoneClient(token)

endpoints = keystoneClient.endpoints()

print "Endpoints:"
for endpoint in endpoints.values():
    print "  %s => %s" % (endpoint['name'], endpoint['adminURL'])
print

tenants = keystoneClient.tenants()

print "Tenants:"
for tenant in tenants.values():
    print "  %s => %s" % (tenant['name'], tenant['id'])
print
```