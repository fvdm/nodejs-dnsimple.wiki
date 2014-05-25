Below are examples of return data you can expect from these methods.

### DomainObject

When below `DomainObject` is mentioned, it looks like the one below.
It is passed through directly from the API.

```js
{ id: 1111,
  user_id: 432,
  registrant_id: null,
  name: 'example.net',
  unicode_name: 'example.net',
  token: 'uwakVhw4AB4ibbn4_gv',
  state: 'hosted',
  language: null,
  lockable: true,
  auto_renew: false,
  whois_protected: false,
  record_count: 13,
  service_count: 0,
  expires_on: null,
  created_at: '2012-08-04T14:31:10.058Z',
  updated_at: '2013-12-23T15:24:50.250Z',
  parsed_expiration_date: null,
  expires_at: null,
  name_server_status: null,
  'private_whois?': false }
```

## domains.list

```js
dnsimple.domains.list( console.log )
```

```js
[ DomainObject,
  DomainObject ]
```

## domains.findByRegex

```js
dnsimple.domains.findByRegex( '\.com$', console.log )
```

```js
[ DomainObject,
  DomainObject ]
```

## domains.show

```js
dnsimple.domains.show( 'example.net', console.log )
```

## domains.add

```js
dnsimple.domains.add( 'mydomain.net', console.log )
```

Success

`DomainObject`

Error

```js
{ [Error: HTTP error]
  code: 400,
  data: { errors: { name: [ 'has already been taken' ] } } }
```

```js
{ [Error: HTTP error]
  code: 400,
  data: { errors: { name: [ 'is an invalid domain' ] } } }
```

## domains.delete

```js
dnsimple.domains.delete( 'mydomain.tld', console.log )
```

Success

`{}`

Error

```js
{ [Error: HTTP error]
  code: 404,
  data: 
   { message: 'Domain `example.net\' not found',
     error: 'Domain `example.net\' not found' } }
```

## domains.resetToken

```js
dnsimple.domains.resetToken( 'example.net', console.log )
```

Success

`DomainObject`

Error

```js
{ [Error: HTTP error]
  code: 404,
  data: 
   { message: 'Domain `example.net\' not found',
     error: 'Domain `example.net\' not found' } }
```