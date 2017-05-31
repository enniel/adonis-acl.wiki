## Working With Roles

#### Create Role

Lets create your first roles.

```js
const roleAdmin = new Role()
roleAdmin.name = 'Administrator'
roleAdmin.slug = 'administrator'
roleAdmin.description = 'manage administration privileges'
yield roleAdmin.save()

const roleModerator = new Role()
roleModerator.name = 'Moderator'
roleModerator.slug = 'moderator'
roleModerator.description = 'manage moderator privileges'
yield roleModerator.save()
```

Before, You should do first, use the `HasRole` trait in Your `User` Model.

```js
class User extends Model {
  ...
  static get traits () {
    return [
      'Adonis/Acl/HasRole'
    ]
  }
  ...
}
```

#### Attach Role(s) To User
```js
const user = yield User.find(1)
yield user.roles().attach([roleAdmin.id, roleModerator.id])
```

#### Detach Role(s) From User

```js
const user = yield User.find(1)
yield user.roles().detach([roleAdmin.id])
```

#### Sync Role(s) To User

```js
const user = yield User.find(1)
yield user.roles().sync([roleAdmin.id, roleModerator.id])
```

#### Get User Roles

Get roles assigned to a user.

```js
const user = yield User.first()
const roles = yield user.getRoles() // ['administrator', 'moderator']
```
