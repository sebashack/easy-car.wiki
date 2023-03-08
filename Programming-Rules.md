The following are the programming rules for this project:


## General rules

- Add types for function arguments and return values wherever possible.
- Functions and methos are in camel case.
- All strings that are visible to users must use Laravel's lang feature. This applies to Controllers and Views.

## Route rules

- All routes must be defined in `src/routes/web.php`.
- Routes must not have any business or presentation logic.
- Route names will be separated by dashes, for instance, `/car-model`.
- Routes must have its fully qualified text form, and won't be imported. An example of fully qualified text form is:
  `'App\Http\Controllers\PublishRequestController@create'` for `/publish-request/create`.
- Authentication/Authorization for routes must be handled via specific middlewares, for example, if a route requires that
  a user be an authenticated admin, you can use `->middleware('auth', 'isAdmin')`.

## Model/Migration rules

- Do not access Model attributes by column names. Please, implemente getters/setters to access/modify Model properties.
- Do not implement setters for an entity's id.
- Database schemas are updated by implementing a new migration that extends/modifies a previous migration. Never edit
  a previously implemented migration.
- Attribute names must be separated by underscores, for example, `last_name`.

## Controller rules

- Each route must be handled by a Controller.
- Do not perform `echo`, `dump` or `print` in Controllers.
- Validations cannot be applied in Controllers. They must be defined for each Model.
- Do not perform authentication logic in Controller. For that matter use a middleware `->middleware('auth', 'isAdmin')`.
- When redirecting, use the `redirect()->route('foo.bar')` style.
- Do not reuse a Controller, that is, never call another's controller method inside a Controller.

## View rules

- All views must be Blade templates.
- All views must extend one of the layouts defined in `src/resources/views`.
- Whenever possible, minimize database queries when accessing model attributes. Load all database entities in as few queries
  as possible unless there is a good reason not to do so--for example, there is a huge number of entities, and they need to be
  paginated.
