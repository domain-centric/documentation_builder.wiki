[//]: # (This file was generated from: doc/template/07-Generating-Documentation-Files.mdt using the documentation_builder package on: 2022-02-08 17:40:04.512720.)
<a id='lib-builder-documentation-builder-dart-documentationbuilder-run'></a>The [documentation_builder](https://pub.dev/packages/documentation_builder) uses several builders that are run with the [build_runner](https://pub.dev/packages/build_runner) package.

The [build_runner](https://pub.dev/packages/build_runner) is started with the following command in the root of the project (ALT+F12 if you are using Android Studio or Intelij):

For a Dart project: ```dart run build_runner build --delete-conflicting-outputs```\
For a Flutter project: ```flutter pub run build_runner build --delete-conflicting-outputs```

You’d better clean up before you re-execute [builder_runner]:

For a Dart project: ```dart run build_runner clean```\
For a Flutter project: ```flutter pub run build_runner clean```


These commands are cumbersome.

You can therefore also create a tool folder in the root of your project and add the following 'generate_markdown_files.dart' file in this folder.

<a id='tool-generate-markdown-files-dart'></a>
```dart
import 'package:documentation_builder/builder/documentation_builder.dart';

main() {
  DocumentationBuilder().run();
}
```


You can now run these commands by running the 'generate_markdown_files.dart' file from your favourite IDE.