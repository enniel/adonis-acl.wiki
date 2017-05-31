## Working With Permissions

#### Create Role Permissions

```js
const createUsersPermission = new Permission()
createUsersPermission.slug = 'create_users'
createUsersPermission.name = 'Create Users'
createUsersPermission.description = 'create users permission'
yield createUsersPermission.save()

const updateUsersPermission = new Permission()
updateUsersPermission.slug = 'update_users'
updateUsersPermission.name = 'Update Users'
updateUsersPermission.description = 'update users permission'
yield updateUsersPermission.save()

const deleteUsersPermission = new Permission()
deleteUsersPermission.slug = 'delete_users'
deleteUsersPermission.name = 'Delete Users'
deleteUsersPermission.description = 'delete users permission'
yield deleteUsersPermission.save()

const readUsersPermission = new Permission()
readUsersPermission.slug = 'read_users'
readUsersPermission.name = 'Read Users'
readUsersPermission.description = 'read users permission'
yield readUsersPermission.save()
```

Before, You should do first, use the `HasPermission` trait in Your `User` Model.

```js
class User extends Model {
  ...
  static get traits () {
    return [
      'Adonis/Acl/HasPermission'
    ]
  }
  ...
}
```

#### Attach Permissions to Role

```js
const roleAdmin = yield Role.find(1)
yield roleAdmin.permissions().attach([
  createUsersPermission.id,
  updateUsersPermission.id,
  deleteUsersPermission.is,
  readUsersPermission.id
])
```

#### Detach Permissions from Role

```js
const roleAdmin = yield Role.find(1)
yield roleAdmin.permissions().detach([
  createUsersPermission.id,
  updateUsersPermission.id,
  deleteUsersPermission.is,
  readUsersPermission.id
])
```

#### Sync Role Permissions

```js
const roleAdmin = yield Role.find(1)
yield roleAdmin.permissions().sync([
  createUsersPermission.id,
  updateUsersPermission.id,
  deleteUsersPermission.is,
  readUsersPermission.id
])
```

#### Get User Permissions

Get permissions assigned to a role.

```js
const roleAdmin = yield Role.find(1)
yield roleAdmin.getPermissions() // ['create_users', 'update_users', 'delete_users', 'read_users']
```

or

```js
const roleAdmin = yield Role.find(1)
yield roleAdmin.permissions().fetch() // collection of permissions
```
