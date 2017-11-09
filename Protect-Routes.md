#### Protect Routes

```js
Route
  .get('/users')
  .middleware(['auth:jwt', 'is:administrator'])

Route
  .get('/posts')
  .middleware(['auth:jwt', 'can:read_posts'])

Route
  .post('/posts')
  .middleware(['auth:jwt', 'can:create_posts'])
```

Or protect using `or` logic.
```php
Route
  .get('/users')
  .middleware(['auth:jwt', 'is:or,administrator,moderator'])
```