# Polymer App

## Getting started

### Activation
```pub global activate polymer_app```

### First Application
    polymer_app new_application awesome_app
    cd awesome_app ; pub get ; pub serve

### Architecture

    - web/
    | - index.html
    | - index.dart
    - lib/
    | - my_app.dart
    | - material.dart (export some polymer_elements for material design)
    | - elements/
      | - elements.dart (export all you generated polymer_elements)
      | - root_element/ (main element of your application)
        | - root_element.dart
        | - root_element.html
        | - root_element.css
        | - theme.html (polymer theme of your application)
    | - routes/
      | - routes.dart (export all you generated route)
      | - home_route/ 
        | - home_route.dart
        | - home_route.html
        | - home_route.css
    | - behaviors/
      | - behaviors.dart (export all you generated behavior)
      | - my_behavior.dart
    | - services/
      | - services.dart (export all you generated services)
      | - my_service.dart
    | - models/
      | - models.dart (export all you generated models)
      | - my_model.dart