### `users`
+ `GET /api/admin/users/:id` - fetches user data
+ `POST /api/admin/users` - creates a new user model
+ `PATCH /api/admin/users/:id` - edits user data

### `session`
+ `POST /api/admin/session` - log in
+ `DELETE /api/admin/session` - log out

### `pages`
+ `GET /api/admin/:site_id/pages/:id` - fetches page's content to be rendered on the edit screen
+ `POST /api/admin/pages` - creates a new page 
+ `PATCH /api/admin/:site_id/pages/:id` - edits page
+ `DELETE /api/admin/:site_id/pages/:id` - deletes page

### `media`
+ `GET /api/admin/:site_id/media` - fetches all media (just images for now) associated with the site (to be displayed on the 'all media' screen)
+ `GET /api/admin/:site_id/media/:id` - fetches a single image
+ `POST /api/admin/media` - uploads an image
+ `PATCH /api/admin/:site_id/media/:id` - edits an image
+ `DELETE /api/admin/:site_id/media/:id` - deletes an image

### `menus`
+ `GET /api/admin/:site_id/menus` - fetches all site menus (for now sites will just have one) 
+ `POST /api/admin/menu` - creates a menu
+ `PATCH /api/admin/:site_id/menu/:id` - edits a menu
+ `DELETE /api/admin/:site_id/menu/:id` - deletes an image

* Note: the menu model will essentially be: id | slug | page_id | link_text

### `settings`
+ `GET /api/admin/:site_id/settings` - fetches site settings (there will be defaults when first loaded)
+ `PATCH /api/admin/:site_id/settings` - edits settings