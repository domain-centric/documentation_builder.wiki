[//]: # (This file was generated from: doc/template/09-Generate-and-Publish-Tool.mdt using the documentation_builder package on: 2022-02-24 16:25:30.687310.)
<a id='lib-src-builder-documentation-builder-dart-documentationbuilder-run'></a>The [documentation_builder](https://pub.dev/packages/documentation_builder) uses several builders that are run with the [build_runner](https://pub.dev/packages/build_runner) package.

The [build_runner] is started with the following command in the root of the project (ALT+F12 if you are using [Android Studio](https://developer.android.com/studio) or [Intellij](https://www.jetbrains.com/idea/)):\
```dart run build_runner build --delete-conflicting-outputs```

You’d better clean up before you re-execute [build_runner](https://pub.dev/packages/build_runner):\
```dart run build_runner clean```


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