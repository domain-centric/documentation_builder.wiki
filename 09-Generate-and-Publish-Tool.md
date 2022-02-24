[//]: # (This file was generated from: doc/template/09-Generate-and-Publish-Tool.mdt using the documentation_builder package on: 2022-02-24 16:30:05.551187.)
You can [generate](https://github.com/domain-centric/documentation_builder/wiki/07-Generating) and [publish](https://github.com/domain-centric/documentation_builder/wiki/08-Publishing) the documentation
files by typing several command in the command line, but this is cumbersome.

You can therefore also create a tool folder in the root of your project and add the following
'generate_markdown_files.dart' file in this folder:
<a id='tool-generate-markdown-files-dart'></a>
```dart
import 'package:documentation_builder/documentation_builder.dart';

main() {
  // You could remove the publishWikiPagesOnGitHub parameter when not applicable
  DocumentationBuilder().run(publishWikiPagesOnGitHub: true);
}
```


You can now run these commands by running the 'generate_markdown_files.dart' file from your
favourite IDE.