#### Protect Routes

```js
Route
  .get('/users')
  .middleware('auth:jwt', 'is:administrator', 'can:read_users')
```

Or protect using `or` logic.
```php
Route
  .get('/users')
  .middleware('auth:jwt', 'is:or,administrator,moderator')
```