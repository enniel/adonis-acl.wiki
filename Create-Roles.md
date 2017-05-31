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

#### Assign Role(s) To User

Lets assign created roles to a User.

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

```js
const user = yield User.find(1)
// by object
yield user.assignRole(roleAdmin)
// or by id
yield user.assignRole(roleAdmin.id)
// or by just a slug
yield user.assignRole('administrator')
```

Or `multiple roles` at once:

```js
// multiple roles in an array
yield user.assignRole([roleAdmin, roleModerator]);
// or mutiple role slugs separated by comma.
yield user.assignRole('administrator, moderator');
```

> **Note:** The system will throw an exception if role does not exists.

#### Revoke Role(s) From User

Similarly, you may revoke roles from user

> **Note:** You can pass an object, an array, role.id or just a slug.

```js
const user = yield User.find(1)
// by object
yield user.revokeRole(roleAdmin)
// or by id
yield user.revokeRole(roleAdmin.id)
// or by just a slug
yield user.revokeRole('administrator')
```

Or `multiple roles` at once:

```js
// multiple roles in an array
yield user.revokeRole([roleAdmin, roleModerator])
// or mutiple role slugs separated by comma or pipe.
yield user.revokeRole('administrator, moderator')
```

> **Note:** The system will throw an exception if role does not exists.

#### Sync Role(s) To User

You can pass an array of role objects, ids or slugs to sync them to a user.

```js
yield user.syncRoles([1,2,3])
yield user.syncRoles('administrator, moderator')
yield user.syncRoles([roleAdmin, roleModerator])
```

> **Note:** The system will throw an exception if role does not exists.

#### Revoke All User Roles

You can revoke all roles assigned to a user.

```js
yield user.revokeAllRoles()
```

#### Get User Roles

Get roles assigned to a user.

```js
const user = yield User.first()
const roles = yield user.getRoles() // ['administrator', 'moderator']
```
