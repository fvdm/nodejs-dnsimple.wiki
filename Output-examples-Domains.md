Below are examples of return data you can expect from these methods.

## domains.list

```js
[ { id: 1111,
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
    'private_whois?': false },
  { id: 2222,
    user_id: 432,
    registrant_id: null,
    name: 'example.com',
    unicode_name: 'example.com',
    token: '4571c8873e3f2a08f',
    state: 'hosted',
    language: null,
    lockable: true,
    auto_renew: false,
    whois_protected: false,
    record_count: 15,
    service_count: 0,
    expires_on: null,
    created_at: '2013-06-03T20:31:22.183Z',
    updated_at: '2014-05-07T04:11:18.706Z',
    parsed_expiration_date: null,
    expires_at: null,
    name_server_status: null,
    'private_whois?': false } ]
```

## domains.findByRegex

## domains.show

## domains.add

## domains.delete

## domains.resetToken

## domains.push

## domains.vanitynameservers