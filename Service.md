#Service

A service work as a Singleton you can directly use in you [element](https://github.com/lejard-h/polymer_app/wiki/PolymerElement), [behavior](https://github.com/lejard-h/polymer_app/wiki/PolymerBehavior), or other service.

    FooService service = new FooService();

## Generation

```polymer_app new service foo```

```polymer_app new service foo -o ./my_lib```

#### 1 file
* foo_service.dart file for your logic.

## Builtins service

### HttpService
Implement all http method ```GET,PUT,POST,DELETE,OPTIONS```

#### TODO
* Auto deserialisation/serialisation of PolymerModel when possible.

See [Polymer Dart Documentations](https://github.com/dart-lang/polymer-dart/wiki) for more infos.