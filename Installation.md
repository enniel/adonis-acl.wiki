# Installation

1. Add package:

```bash
$ npm i adonis-acl --save
```
or

```bash
$ yarn add adonis-acl
```

2. Register ACL providers inside the your start/app.js file.

```js
const providers = [
  ...
  'adonis-acl/providers/AclProvider',
  ...
]

const aceProviders = [
  ...
  'adonis-acl/providers/CommandsProvider',
  ...
]
```

3. Setting up aliases inside `start/app.js` file.

```js
const aliases = {
  ...
  Role: 'Adonis/Acl/Role',
  Permission: 'Adonis/Acl/Permission',
  ...
}
```

4. Setting up traits to `User` model.

```js
class User extends Model {
  ...
  static get traits () {
    return [
      '@provider:Adonis/Acl/HasRole',
      '@provider:Adonis/Acl/HasPermission'
    ]
  }
  ...
}
```

5. Setting up middlewares inside `start/kernel.js` file.

```js
const namedMiddleware = {
  ...
  is: 'Adonis/Acl/Is',
  can: 'Adonis/Acl/Can',
  ...
}
```

6. Publish the package migrations to your application and run these with `./ace migrations:run`.

```bash
$ ./ace acl:setup
```