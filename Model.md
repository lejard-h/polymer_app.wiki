#Model

A Model extend ```PolymerModel``` class to implement ```fromMap, toMap, fromJson, toJson``` methods.
```PolymerModel``` extend ```JsProxy``` so you can use ```@reflectable```.

## Generation

```polymer_app new model foo```

```polymer_app new model foo -o ./my_lib```

#### 1 file
* foo_model.dart file for your logic.

## TODO
* Auto deserialisation/serialisation by using package like [dson](https://pub.dartlang.org/packages/dson) or [redstone_mapper](https://pub.dartlang.org/packages/redstone_mapper)

See [Polymer Dart Documentations](https://github.com/dart-lang/polymer-dart/wiki) for more infos.