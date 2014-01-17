rAPIdo provides a convenient way for Rest API definition. This is done using a DSL which is 
used for API code generation targeting languages like Python, Scala, ...

### Example: OpenStack Keystone

#### Specification

In the following example we specify the keystone authentication service defined in 
OpenStack.

```
type Credential = { username:String, password:String, tenantName: String? }

type Authentication = {auth: {passwordCredentials: {username: String, password: String}}, tenantName: String?}

type Token = {access: {token: {issued_at: String, expires: String, id: String}}}
type Error = {error: { code:Int, title: String, message: String}}

service keystone {
    authenticate: Credential => Token or Error = GET BODY[Authentication]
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