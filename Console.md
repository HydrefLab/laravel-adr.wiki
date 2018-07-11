Package adds 4 console commands for generating actions and responders.

### `artisan make:adr:action`

Running `php artisan make:adr:action MyAwesomeAction` will create new `MyAwesomeAction` class in `app/Http/Actions` 
directory.
 
Command takes one argument:
* `name` - action's class name.
 
Command takes two options:
* `-r` or `--responder` - flag to generate responder class along with the action class (giving example above,
`MyAwesomeActionResponder` class will be generated in `app/Http/Responders` directory; action class will have 
`$responderClass` property automatically set),
* `-t` or `--responder_type` - flag to indicate responder's type: `api` or `web`.

### `artisan make:adr:action_resource`

Running `php artisan make:adr:action_resource Users` will create resource-like actions (5 or 7). All classes will be 
generated in `app/Http/Actions` directory.

Command takes one argument:
* `name` - resource name (with namespace).

Command takes four options:
* `-r` or `--responder` - flag to generate responder classes along with actions (it will behave in the same way as 
command above, i.e. generate set or responders and bind them with controller via class property),
* `-t` or `--responder_type` - flag to indicate responders type: `api` or `web`,
* `-o` or `--only` - flag to set which resource type to generate (similar to route options),
* `-e` or `--except` - flag to set which resource type not to generate (similar to route options).

Example:
```
php artisan make:adr:action_resource Users -r -t=api
```
will generate 5 action classes and 5 responders classes:
* `DestroyUserAction`, `IndexUsersAction`, `ShowUserAction`, `StoreUserAction`, `UpdateUserAction` (all in `app/Http/Actions`),
* `DestroyUserActionResponder`, `IndexUsersActionResponder`, `ShowUserActionResponder`, `StoreUserActionResponder`, 
`UpdateUserActionResponder` (all in `app/Http/Responders`).

### `artisan make:adr:responder`

Running `php artisan make:adr:responder MyAwesomeActionResponder` will create new `MyAwesomeActionResponder` class in
`app/Http/Responders` directory.

Command takes one argument:
* `name` - responder's class name.
 
Command takes one option:
* `-t` or `--type` - flag to indicate responder's type: `api` or `web`.

### `artisan make:adr:responder_resource`

Running `php artisan make:adr:responder_resource Users` will create resource-like responders (5 or 7). All classes will be 
generated in `app/Http/Responders` directory.

Command takes one argument:
* `name` - resource name (with namespace).

Command takes three options:
* `-t` or `--type` - flag to indicate responders type: `api` or `web`,
* `-o` or `--only` - flag to set which resource type to generate (similar to route options),
* `-e` or `--except` - flag to set which resource type not to generate (similar to route options).