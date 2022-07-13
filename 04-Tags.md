[//]: # (This file was generated from: doc/template/04-Tags.mdt using the documentation_builder package on: 2022-07-13 14:15:10.308373.)
<a id='lib-src-parser-tag-parser-dart-tag'></a>[Tag](https://github.com/domain-centric/documentation_builder/wiki/04-Tags#lib-src-parser-tag-parser-dart-tag)s are specific texts in [Template]s that are replaced by the
 [DocumentationBuilder](https://github.com/domain-centric/documentation_builder/wiki/01-Documentation-Builder#lib-src-builder-documentation-builder-dart-documentationbuilder) with other information
 (e.g. by an imported Dart Documentation Comment) before the
 [GeneratedFile](https://github.com/domain-centric/documentation_builder/wiki/03-Markdown-Template-Files#lib-src-builder-documentation-model-builder-dart-generatedfile) is written.

[Tag](https://github.com/domain-centric/documentation_builder/wiki/04-Tags#lib-src-parser-tag-parser-dart-tag)s:
- are surrounded by curly brackets: {}
- start with a name: e.g.  {ImportFile&rcub;
- may have [Attribute](https://github.com/domain-centric/documentation_builder/wiki/05-Links#title-attribute)s after the name:
  e.g. {ImportFile path='OtherTemplateFile.mdt' title='## Other Template File'&rcub;


<a id='tag-attributes'></a>
## Tag Attributes
[Tag](https://github.com/domain-centric/documentation_builder/wiki/04-Tags#lib-src-parser-tag-parser-dart-tag)s can contain [Attribute](https://github.com/domain-centric/documentation_builder/wiki/05-Links#title-attribute)s. These contain additional information for the [Tag](https://github.com/domain-centric/documentation_builder/wiki/04-Tags#lib-src-parser-tag-parser-dart-tag).
[Attribute](https://github.com/domain-centric/documentation_builder/wiki/05-Links#title-attribute)s can be mandatory or optional.

The following paragraphs describe common attributes:

<a id='title-attribute'></a>
### Title Attribute
You can specify a title with a [TitleAttribute](https://github.com/domain-centric/documentation_builder/wiki/05-Links#title-attribute).
[TitleAttribute](https://github.com/domain-centric/documentation_builder/wiki/05-Links#title-attribute)s are often optional.

You can precede the title with a number of hashes #: to indicate the title level, e.g.:
- #=chapter
- ##=paragraph
- ###=sub paragraph

[TitleAttribute](https://github.com/domain-centric/documentation_builder/wiki/05-Links#title-attribute) example: title='## My Title'

A [TitleAttribute](https://github.com/domain-centric/documentation_builder/wiki/05-Links#title-attribute)s can be referenced in the documentation, e.g. with a [MarkdownFileLink](https://github.com/domain-centric/documentation_builder/wiki/05-Links#markdown-file-links) or [DartCodeLink](https://github.com/domain-centric/documentation_builder/wiki/05-Links#dart-code-links)


<a id='project-file-path-attribute'></a>
### Project File Path Attribute
A [ProjectFilePath](https://github.com/domain-centric/documentation_builder/wiki/04-Tags#project-file-path-attribute) is a reference to a file in your source project
- The [ProjectFilePath](https://github.com/domain-centric/documentation_builder/wiki/04-Tags#project-file-path-attribute) is always relative to root directory of the project directory.
- The [ProjectFilePath](https://github.com/domain-centric/documentation_builder/wiki/04-Tags#project-file-path-attribute) will always be within the project directory, that is they will never contain "../".
- The [ProjectFilePath](https://github.com/domain-centric/documentation_builder/wiki/04-Tags#project-file-path-attribute) always uses forward slashes as path separators, regardless of the host platform (also for Windows).

Example: doc/wiki/Home.md


<a id='dart-code-path-attribute'></a>
### Dart Code Path Attribute
A [DartCodePath](https://github.com/domain-centric/documentation_builder/wiki/04-Tags#dart-code-path-attribute) is a reference to a piece of your Dart source code.
This could be anything from a whole dart file to one of its members.
Format: <[DartFilePath](https://github.com/domain-centric/documentation_builder/wiki/04-Tags#dart-file-path-attribute)>|<[DartMemberPath](https://github.com/domain-centric/documentation_builder/wiki/04-Tags#dart-member-path-attribute)>
- <[DartFilePath](https://github.com/domain-centric/documentation_builder/wiki/04-Tags#dart-file-path-attribute)> (required) is a [DartFilePath](https://github.com/domain-centric/documentation_builder/wiki/04-Tags#dart-file-path-attribute) to a Dart file without dart extension, e.g. lib/my_library.dart
- |: the <[DartFilePath](https://github.com/domain-centric/documentation_builder/wiki/04-Tags#dart-file-path-attribute)> and <[DartMemberPath](https://github.com/domain-centric/documentation_builder/wiki/04-Tags#dart-member-path-attribute)> are separated with a vertical bar | when there is a [DartMemberPath](https://github.com/domain-centric/documentation_builder/wiki/04-Tags#dart-member-path-attribute).
- <[DartMemberPath](https://github.com/domain-centric/documentation_builder/wiki/04-Tags#dart-member-path-attribute)> (optional) is a dot separated path to the member inside the Dart file, e.g.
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
A [DartFilePath](https://github.com/domain-centric/documentation_builder/wiki/04-Tags#dart-file-path-attribute) is a [ProjectFilePath](https://github.com/domain-centric/documentation_builder/wiki/04-Tags#project-file-path-attribute) to a dart file.
It must end with a '.dart' extension.

Example: lib/my_library.dart


<a id='dart-member-path-attribute'></a>
### Dart Member Path Attribute
A [DartMemberPath](https://github.com/domain-centric/documentation_builder/wiki/04-Tags#dart-member-path-attribute) is a dot separated path to a member inside the Dart file.
It is a part of a [DartCodePath](https://github.com/domain-centric/documentation_builder/wiki/04-Tags#dart-code-path-attribute).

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
<a id='tag-types'></a>



## Tag types

The following paragraphs will explain the different tags:

<a id='import-file-tag'></a>
### Import File Tag
- **{ImportFile file:'OtherTemplateFile.mdt' title='## Other Template File'&rcub;**
- Imports another text file or markdown file.
- Attributes:
  - path= (required) A [ProjectFilePath](https://github.com/domain-centric/documentation_builder/wiki/04-Tags#project-file-path-attribute) to a file that needs to be imported.
    This may be any type of text file (e.g. .mdt file).
  - title= (optional) See [TitleAttribute](https://github.com/domain-centric/documentation_builder/wiki/05-Links#title-attribute)


<a id='import-code-tag'></a>
### Import Code Tag
- **{ImportCodeTag file:'file_to_import.txt' title='## Code example'&rcub;**
- Imports a (none Dart) code file.
- Attributes:
  - path= (required) A [ProjectFilePath](https://github.com/domain-centric/documentation_builder/wiki/04-Tags#project-file-path-attribute) a file path that needs to be imported as a (none Dart) code example. See also [ImportDartCodeTag](https://github.com/domain-centric/documentation_builder/wiki/04-Tags#import-dart-code-tag) to import Dart code
  - title= (optional) See [TitleAttribute](https://github.com/domain-centric/documentation_builder/wiki/05-Links#title-attribute)


<a id='import-dart-code-tag'></a>
### Import Dart Code Tag
- **{ImportDartCodeTag file:'file_to_import.dart' title='## Dart code example'&rcub;**
- Imports a (none Dart) code file.
- Attributes:
  - path= (required) A [DartFilePath](https://github.com/domain-centric/documentation_builder/wiki/04-Tags#dart-file-path-attribute) to be imported as a Dart code example. See also [ImportCodeTag](https://github.com/domain-centric/documentation_builder/wiki/04-Tags#import-code-tag) to import none Dart code.
  - title= (optional) See [TitleAttribute](https://github.com/domain-centric/documentation_builder/wiki/05-Links#title-attribute)


<a id='import-dart-documentation-comments-tag'></a>
### Import Dart Documentation Comments Tag
- **{ImportDartDoc path='lib\my_lib.dart|MyClass' title='## My Class'&rcub;**
- Imports Dart documentation comments from a library member of a dart file.
- Attributes:
  - path= (required) A [DartCodePath](https://github.com/domain-centric/documentation_builder/wiki/04-Tags#dart-code-path-attribute) to be imported Dart comments.
  - title= (optional) See [TitleAttribute](https://github.com/domain-centric/documentation_builder/wiki/05-Links#title-attribute)


<a id='table-of-contents-tag'></a>
### Table Of Contents Tag
- **{TableOfContents title='## Table of contents example'&rcub;**
- Creates a table of contents.
- Attributes:
  - title= (optional) See [TitleAttribute](https://github.com/domain-centric/documentation_builder/wiki/05-Links#title-attribute)


<a id='mit-license-tag'></a>
### MIT License Tag
- **{MitLicense name='CopyRight holder'&rcub;**
- Writes the MIT License with current year and copyright holder
- Attributes:
  - name= (required) Copyright holder name.

