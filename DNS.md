> **API docs: http://developer.dnsimple.com/domains/records/**

Add a record
------------

```js
var input = {
  record: {
    name: 'office',
    record_type: 'A',
    content: '1.2.3.4'
  }
};

dnsimple ('POST', '/domains/two.com/records', input, function (err, data) {
  if (err) { return console.log (err); }
  console.log ('Record \'%s\' created for %s', data.record.name, data.record.domain_id);
});
```
