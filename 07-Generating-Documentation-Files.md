[//]: # (This file was generated from: doc/template/07-Generating-Documentation-Files.mdt using the documentation_builder package on: 2022-02-09 10:40:11.749421.)
{importDartDoc path='lib/builder/documentation_builder.dart|DocumentationBuilder.run'}

These commands are cumbersome.

You can therefore also create a tool folder in the root of your project and add the following 'generate_markdown_files.dart' file in this folder.

<a id='tool-generate-markdown-files-dart'></a>
```dart
import 'package:documentation_builder/documentation_builder.dart';

main() {
  DocumentationBuilder().run();
}
```


You can now run these commands by running the 'generate_markdown_files.dart' file from your favourite IDE.