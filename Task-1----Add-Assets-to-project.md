# Assets

**Flutter apps** can include both **code and assets** (sometimes called resources). An asset is a file that is bundled and deployed with your app, and is accessible at runtime. 

Common types of assets include static data (for example, JSON files), configuration files, icons, and images (JPEG, WebP, GIF, animated WebP/GIF, PNG, BMP, and WBMP).

Flutter uses the ```pubspec.yaml``` file, located at the root of your project, to identify assets required by an app.

```yaml
name: eventpagetask
description: Task 1

version: 1.0.0+1

environment:
  sdk: ">=2.1.0 <3.0.0"

dependencies:
  flutter:
    sdk: flutter
  cupertino_icons: ^0.1.2

dev_dependencies:
  flutter_test:
    sdk: flutter

flutter:
  uses-material-design: true
  assets:            #Indentation is important while adding files
    - logo.png       #Files to be used as assets are provided here
    - oc.png
    - hawkeye.png
    - gambit.png
    - cicada.png 
```

## Steps to add and use Assets in your Project:

- Create ```assets``` folder in your project subdirectory
- Copy all images to be used as font into this directory
- Goto ```pubspec.yaml``` file in your project and make the necessary changes as shown above 
- Use the **Image Assets** in your program freely using Image.asset() 

> ```Dart
>
> ...
>    
>     return Container(
>        child: Image.asset('logo.png'),
>     );
>
>....
>
>```
