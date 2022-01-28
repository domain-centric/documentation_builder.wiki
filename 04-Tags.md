[//]: # (This file was generated from: doc/template/04-Tags.mdt using the documentation_builder package on: 2022-01-28 11:13:34.104195.)
<a id='lib-parser-tag-parser-dart-tag'></a>[Tag](https://github.com/domain-centric/documentation_builder/wiki/04-Tags#lib-parser-tag-parser-dart-tag)[DocumentationBuilder](https://github.com/domain-centric/documentation_builder/wiki/01-Documentation-Builder#lib-builder-documentation-builder-dart-documentationbuilder)[GeneratedFile](https://github.com/domain-centric/documentation_builder/wiki/03-Markdown-Template-Files#lib-builder-template-builder-dart-generatedfile)[Tag](https://github.com/domain-centric/documentation_builder/wiki/04-Tags#lib-parser-tag-parser-dart-tag)[Attribute](https://github.com/domain-centric/documentation_builder/wiki/06-Badges#tool-tip-attribute)s after the name:
  e.g. {ImportFile path='OtherTemplateFile.mdt' title='## Other Template File'&rcub;
<a id='tag-attributes'></a>
## Tag Attributes
[Tag](https://github.com/domain-centric/documentation_builder/wiki/04-Tags#lib-parser-tag-parser-dart-tag)[Attribute](https://github.com/domain-centric/documentation_builder/wiki/06-Badges#tool-tip-attribute)[Tag](https://github.com/domain-centric/documentation_builder/wiki/04-Tags#lib-parser-tag-parser-dart-tag)[Attribute](https://github.com/domain-centric/documentation_builder/wiki/06-Badges#tool-tip-attribute)s can be mandatory or optional.
<a id='title-attribute'></a>
### Title Attribute
You can specify a title with a [TitleAttribute](https://github.com/domain-centric/documentation_builder/wiki/04-Tags#title-attribute)[TitleAttribute](https://github.com/domain-centric/documentation_builder/wiki/04-Tags#title-attribute)[TitleAttribute](https://github.com/domain-centric/documentation_builder/wiki/04-Tags#title-attribute)[TitleAttribute](https://github.com/domain-centric/documentation_builder/wiki/04-Tags#title-attribute)[MarkdownFileLink](https://github.com/domain-centric/documentation_builder/wiki/05-Links#markdown-file-links)[DartCodeLink](https://github.com/domain-centric/documentation_builder/wiki/05-Links#dart-code-links)
<a id='project-file-path-attribute'></a>
### Project File Path Attribute
A [ProjectFilePath](https://github.com/domain-centric/documentation_builder/wiki/04-Tags#project-file-path-attribute)[ProjectFilePath](https://github.com/domain-centric/documentation_builder/wiki/04-Tags#project-file-path-attribute)[ProjectFilePath](https://github.com/domain-centric/documentation_builder/wiki/04-Tags#project-file-path-attribute)[ProjectFilePath](https://github.com/domain-centric/documentation_builder/wiki/04-Tags#project-file-path-attribute) always uses forward slashes as path separators, regardless of the host platform (also for Windows).

Example: doc/wiki/Home.md
<a id='dart-code-path-attribute'></a>
### Dart Code Path Attribute
A [DartCodePath](https://github.com/domain-centric/documentation_builder/wiki/04-Tags#dart-code-path-attribute)[DartFilePath](https://github.com/domain-centric/documentation_builder/wiki/04-Tags#dart-file-path-attribute)[DartMemberPath](https://github.com/domain-centric/documentation_builder/wiki/04-Tags#dart-member-path-attribute)[DartFilePath](https://github.com/domain-centric/documentation_builder/wiki/04-Tags#dart-file-path-attribute)[DartFilePath](https://github.com/domain-centric/documentation_builder/wiki/04-Tags#dart-file-path-attribute)[DartFilePath](https://github.com/domain-centric/documentation_builder/wiki/04-Tags#dart-file-path-attribute)[DartMemberPath](https://github.com/domain-centric/documentation_builder/wiki/04-Tags#dart-member-path-attribute)[DartMemberPath](https://github.com/domain-centric/documentation_builder/wiki/04-Tags#dart-member-path-attribute)[DartMemberPath](https://github.com/domain-centric/documentation_builder/wiki/04-Tags#dart-member-path-attribute)> (optional) is a dot separated path to the member inside the Dart file, e.g.
  - .constantName
  - .functionName
  - .EnumName (optionally followed by a dot and a enum value)
  - .ClassName (optionally followed by a dot and a class member such as a field name or method name)
  - .ExtensionName  (optionally followed by a dot and a extension member such as a field name or method name)

Examples:
- lib/my_library.dart
- lib/my_library.dart|myConstant
- lib/my_library.dart|myFunction
- lib/my_library.dart|MyEnum
- lib/my_library.dart|MyEnum.myValue
- lib/my_library.dart|MyClass
- lib/my_library.dart|MyClass.myFieldName
- lib/my_library.dart|MyClass.myFieldName.get
- lib/my_library.dart|MyClass.myFieldName.set
- lib/my_library.dart|MyClass.myMethod
- lib/my_library.dart|MyExtension
- lib/my_library.dart|MyExtension.myFieldName
- lib/my_library.dart|MyExtension.myFieldName.get
- lib/my_library.dart|MyExtension.myFieldName.set
- lib/my_library.dart|MyExtension.myMethod
<a id='dart-file-path-attribute'></a>
### Dart File Path Attribute
A [DartFilePath](https://github.com/domain-centric/documentation_builder/wiki/04-Tags#dart-file-path-attribute)[ProjectFilePath](https://github.com/domain-centric/documentation_builder/wiki/04-Tags#project-file-path-attribute) to a dart file.
It must end with a '.dart' extension.

Example: lib/my_library.dart
<a id='dart-member-path-attribute'></a>
### Dart Member Path Attribute
A [DartMemberPath](https://github.com/domain-centric/documentation_builder/wiki/04-Tags#dart-member-path-attribute)[DartCodePath](https://github.com/domain-centric/documentation_builder/wiki/04-Tags#dart-code-path-attribute).

Examples:
- myConstant
- myFunction
- MyEnum
- MyEnum.myValue
- MyClass
- MyClass.myFieldName
- MyClass.myFieldName.get
- MyClass.myFieldName.set
- MyClass.myMethod
- MyExtension
- MyExtension.myFieldName
- MyExtension.myFieldName.get
- MyExtension.myFieldName.set
- MyExtension.myMethod
<a id='import-file-tag'></a>
### Import File Tag
- **{ImportFile file:'OtherTemplateFile.mdt' title='## Other Template File'&rcub;**
- Imports another text file or markdown file.
- Attributes:
  - path= (required) A [ProjectFilePath](https://github.com/domain-centric/documentation_builder/wiki/04-Tags#project-file-path-attribute)[TitleAttribute](https://github.com/domain-centric/documentation_builder/wiki/04-Tags#title-attribute)
<a id='import-code-tag'></a>
### Import Code Tag
- **{ImportCodeTag file:'file_to_import.txt' title='## Code example'&rcub;**
- Imports a (none Dart) code file.
- Attributes:
  - path= (required) A [ProjectFilePath](https://github.com/domain-centric/documentation_builder/wiki/04-Tags#project-file-path-attribute)[ImportDartCodeTag](https://github.com/domain-centric/documentation_builder/wiki/04-Tags#import-dart-code-tag)[TitleAttribute](https://github.com/domain-centric/documentation_builder/wiki/04-Tags#title-attribute)
<a id='import-dart-code-tag'></a>
### Import Dart Code Tag
- **{ImportDartCodeTag file:'file_to_import.dart' title='## Dart code example'&rcub;**
- Imports a (none Dart) code file.
- Attributes:
  - path= (required) A [DartFilePath](https://github.com/domain-centric/documentation_builder/wiki/04-Tags#dart-file-path-attribute)[ImportCodeTag](https://github.com/domain-centric/documentation_builder/wiki/04-Tags#import-code-tag)[TitleAttribute](https://github.com/domain-centric/documentation_builder/wiki/04-Tags#title-attribute)
<a id='import-dart-documentation-comments-tag'></a>
### Import Dart Documentation Comments Tag
- **{ImportDartDoc path='lib\my_lib.dart|MyClass' title='## My Class'&rcub;**
- Imports Dart documentation comments from a library member of a dart file.
- Attributes:
  - path= (required) A [DartCodePath](https://github.com/domain-centric/documentation_builder/wiki/04-Tags#dart-code-path-attribute)[TitleAttribute](https://github.com/domain-centric/documentation_builder/wiki/04-Tags#title-attribute)
<a id='table-of-contents-tag'></a>
### Table Of Contents Tag
- **{TableOfContents title='## Table of contents example'&rcub;**
- Creates a table of contents.
- Attributes:
  - title= (optional) See [TitleAttribute](https://github.com/domain-centric/documentation_builder/wiki/04-Tags#title-attribute)

