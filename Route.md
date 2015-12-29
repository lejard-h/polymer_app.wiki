#Route

## Generation

```polymer_app new route foo /foo```

```polymer_app new route foo /foo -o ./my_lib```

#### 3 files
* foo_route/foo_route.dart file for your logic.
* foo_route/foo_route.html for the view.
* foo_route/foo_route.css for style.

## Usage

```polymer_app``` use the package [polymer_app_router](https://github.com/lejard-h/polymer_app_router).

### Example 1
To use your ```foo_route``` you need to include it inside a ```polymer_app_router``` element.

    <polymer-app-router>
        <foo-route name="Foo" path="/foo"></foo-route>
    </polymer-app-router>

### Example 2
But there is a cleaner way (temporally).
If you create your app with ```polymer_app new app my_app``` command.
You can integrate it inside the ```root_element```.

#### root_element.dart

     List<Page> _pages = [
         ...
         new Page('Foo', '/foo', document.createElement('foo-route') as PolymerAppRouteBehavior)
         ...
     ];

The route is automatically integrate to the ```polymer_app_router``` element in the ```root_element```.

    <polymer-app-router pages="{{pages}}">
    </polymer-app-router>

## TODO
* Replace ```new Page('Foo', '/foo', document.createElement('foo-route') as PolymerAppRouteBehavior)``` way by a ```@Route('Foo', '/foo')``` annotation on the ```foo_route``` element.

See [Polymer Dart Documentations](https://github.com/dart-lang/polymer-dart/wiki) for more infos.