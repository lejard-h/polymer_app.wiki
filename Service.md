#Service

The service is instantiate once when you load your app.
You can access to the service with his name.

##Example
```
@serializable
@service
class AuthService extends PolymerService {
    @observable String foo = "bar"

    ///call at the service instantiation
    init(){}
}
...
AuthService auth_service = PolymerService.getService("auth");
```

A service extend PolymerService extend PolymerModel so you can use your service as a model direclty in the DOM

```
<span>{{auth_service.foo}}</span>
```

## Generation

```polymer_app new_service foo```


#### 1 file
* foo_service.dart file for your logic.

## Builtins service

### HttpService
Implement all http method ```GET,PUT,POST,DELETE,OPTIONS```

```PolymerService.getService("http"); ```

See [Polymer Dart Documentations](https://github.com/dart-lang/polymer-dart/wiki) for more infos.