#Serializer

##Usage

    import "package:polymer_app/serializer.dart"; 


    @serializable
    class MyPolymerModel extends PolymerModel {
       String foo = "bar";
    }

### Basic

    MyPolymerModel model = new MyPolymerModel();
    String json = model.toJson();
    Map map = model.toMap;

    MyPolymerModel decode = Serializer.fromJson(json, MyPolymerModel);
    decode = Serializer.fromMap(map, MyPolymerModel);

#### Json output

```{"@dart_type":"MyPolymerModel","foo":"bar")```

### List

    List list = [ new MyPolymerModel() ]]
    String json = Serializer.toJson(list);

    List decode = Serializer.fromJson(json, MyPolymerModel);

