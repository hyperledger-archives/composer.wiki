## Introduction
Connection profiles are used by client side applications, playground, The rest server and unit tests to be able to connect to some type of distributed ledger. Connection profiles are used by `connectors` to determine how to connect to the required implementation. Currently there are 3 connectors
- embedded
- web
- hlfv1
A connection profile defines which connector to use and then also provides information about what to connect to and how, if required.
The connection profile format is different between 0.16.x and master. The format of each branch will be discussed separately.
In the case of the embedded and web connectors, their connection profiles are simple. A 0.16.x version for embedded and web look like
```
{
   name: 'embedded',
   type: 'embedded'
}
```
```
{
   name: 'web',
   type: 'web'
}

```
The master branch versions are almost identical except you replace `type` with `'x-type'`. Note you must surround x-type with single quotes.