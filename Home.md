# Notes

These are my notes as I faff about with Laravel.

## Setup

Installing mycrypt for php5 locally:

    xcode-select --install
    brew install php55-mcrypt
    /usr/local/opt/php55/bin/php -S localhost:8888 -t public/

Need to `chmod+x artisan`

Ensure `/vendor` is in `.gitignore`

## Migrations

`artisan make:migration` creates files in database/migrations/xxx then `artisan migrate` to run

`artisan rollback` to undo. `artisan migrate:status` to see what has been applied.

## Make some Models and Controllers

`artisan make:model xxx` creates a nice model class in /app/xxx.php with

`artisan make:controller xxxController` makes a new controller file in `/app/Http/Controllers/` with `index() create() store()` etc.

## Views

Views go into `/resources/views/` just as whatever.blade.php files. Sub-directories allow you to reference like: `return view('reminders.show')`.

Normal blade variable output tags are `{{ $variable }}`

Template variable output is escaped by default, to unescape (for example, if you've got HTML in a variable) you can output unescaped with: `{!! $variable !!}`

## Route Model Binding

Bang this into routes.php - `Route::resource('<modelname>', 'xxxController');` and you then automagically get a bunch of routes for <modelname>/create <modelname>/edit etc