rAPIdo provides a convenient way for Rest API definition. This is done using a DSL which is 
used for API code generation targeting languages like Python, Scala, ...

### Example: OpenStack Keystone

#### Specification

In the following example we specify the keystone authentication service defined in 
OpenStack.

```
type Authentication = {auth:{passwordCredentials: {username:string, password:string}}, tenantName:string?}
type Token = {access:{token: {issued_at:string, expires:string, id:string}}}
type Access = {access:Token }
type Error = {error:{ code:int, title:string, message:string}}

type AuthToken = { 'X-Auth-Token':string }
type Endpoints = { endpoints:{ name:string}* }

service keystone {
    authenticate: Authentication => Token or Error = GET BODY[Authentication]
    endpoints: { tokenId:string } with AuthToken => Endpoints = GET[<tokenId>/endpoints] HEADER[AuthToken]
}

route keystone [v2.0/tokens]

client openStackRest provides keystone
```

#### Generation

Once this definition is available we can generate the corresponding API in Python for example.

``` shell
$ scala rapido_2.10-0.1.0.jar --lang python --api keystone.spec --out openstack.py
...
```

#### Using the API

``` python
$ python
python
Python 2.7.5 (default, Aug 25 2013, 00:04:04)
Type "help", "copyright", "credits" or "license" for more information.
>>> from openstack import *
>>> os = openStackRest("myhost:5000")
os = openStackRest("myhost:5000")
>>> os.keystone().authenticate({"username":"...", "password":"..."})
{"access":{...}}
```