* **API docs: http://developer.dnsimple.com/domains/**

Add a domain
------------

```js
var input = {domain: {name: 'two.com'}};
dnsimple ('POST', '/domains', input, function (err, data) {
  if (err) { return console.log (err); }
  console.log ('%s created with ID %s', data.domain.name, data.domain.id);
});
```

List domains
------------

```js
dnsimple ('GET', '/domains', function (err, data) {
  if (err) { return console.log (err); }
  data.forEach (function (res) {
    console.log ('%s - %s records', res.domain.name, res.domain.record_count);
  });
});
```

Register domain
---------------

```js
var input {domain: {name: 'two.com'}};
dnsimple ('POST', '/domain_registrations', input, function (err, data) {
  if (err) { return console.log (err); }
  console.log ('%s is registered!', data.domain.name);
});
```

Delete domain
-------------

```js
dnsimple ('DELETE', '/domains/two.com', function (err, data) {
  if (err) { return console.log (err); }
  console.log ('all good');
});
```