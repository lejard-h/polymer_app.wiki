#Route

## Generation

```polymer_app new route foo /foo```

```polymer_app new route foo /foo -o ./my_lib```

#### 3 files
* foo_route/foo_route.dart file for your logic.
* foo_route/foo_route.html for the view.
* foo_route/foo_route.css for style.

## Usage

To create a Route Element manually, you need to use the behavior ```PolymerAppRouteBehavior``` and annotate the class with ```@PolymerRoute```.

    @PolymerRoute("Home", "/home")
    @PolymerRegister('home-route')
    class HomeRoute extends PolymerElement with PolymerAppRouteBehavior {
      enter(RouteEnterEvent event, [Map params]) {}
    }

The route is automatically include in the ```root-element``` with the ```PolymerRouterBehavior``` class.

```polymer_app``` use the package [polymer_app_router](https://github.com/lejard-h/polymer_app_router);

### Navigate

    import 'package:polymer_app_router/polymer_app_router.dart' show PolymerRouter;

    PolymerRouter.goToDefault(
      {Map parameters,
      Route startingFrom,
      bool replace: false,
      Map queryParameters,
      bool forceReload: false})

    PolymerRouter.goToDefault(
       {Map parameters,
       Route startingFrom,
       bool replace: false,
       Map queryParameters,
       bool forceReload: false})


See [Polymer Dart Documentations](https://github.com/dart-lang/polymer-dart/wiki) for more infos.