[//]: # (This file was generated from: doc/template/02-Markdown-Template-Files.mdt using the documentation_builder package on: 2021-09-24 23:23:26.932928.)
<a id='lib-builder-template-builder-dart-templatefile'></a>[TemplateFile]s are text files with that can contain:
- [Markdown](https://www.markdownguide.org/cheat-sheet/) text
- [Tag]s
- [Link]s
- [Badge]s

[TemplateFile]s are converted to [GeneratedFile]s


<a id='lib-builder-template-builder-dart-markdowntemplatefile'></a>[MarkdownTemplateFile]s are [TemplateFile]s that have a MarkDownTemplate (.mdt) extension.


<a id='lib-builder-template-builder-dart-generatedfile'></a>The [DocumentationBuilder] converts [TemplateFile]s to [GeneratedFile]s.
It will replace the following with generated text:
- [Tag]s
- [Link]s
- [Badge]s

[GeneratedFile]s may have a different file extensions.
e.g. [MarkdownTemplateFile] (with .mdt extension) will typically be translated
to MarkDown files (with .md extension) extension.


<a id='readme-template-file'></a>
# README template file
A README.md file is typically the first item a visitor will see when visiting
your package on https://pub.dev or visiting your code on https://github.com.

A README.md file typically include information on:
- What the project does
- Why the project is useful
- How to use it
- other relevant high level information

A README.mdt is a [TemplateFile] that is used by the [DocumentationBuilder]
to create or override the README.md file in the root of your dart project.


<a id='changelog-template-file'></a>
# CHANGELOG template file
A CHANGELOG.md is a log or record of all notable changes made to a project.
To support tools that parse CHANGELOG.md, use the following format:
- Each version has its own section with a heading.
- The version headings are either a chapter (#) or a paragraph (##).
- The version heading text contains a package version number, optionally prefixed with “v”.

A CHANGELOG.mdt is a [TemplateFile] that is used by the [DocumentationBuilder]
to create or override the CHANGELOG.md file in the root of your dart project.

A CHANGELOG.mdt can use the [TODO CHANGELOG_TAG] which will generate the
versions assuming you are using GitHub and mark very version as a milestone


<a id='wiki-template-files'></a>
# Wiki template files
Project's that are stored in [Github](https://github.com/) can have wiki pages.
[Github](https://github.com/) wiki pages are [WikiTemplateFactory]s.
See [Github Wiki pages](TODO%20Add%20link) for more information.


Any [TemplateFile] is considered to be a [WikiTemplateFactory] when:
- Its name is: Home.mdt This is the wiki landing page which often contains a [TableOfContentTag]
- Its name starts with 2 digits, and has a .mdt extension (e.g.: 08-Getting-Started.mdt)

All generated [WikiTemplateFactory]s are stored in the doc/<project name&gt;.wiki directory.
This directory is a clone of the [GitHub wiki repository](https://docs.github.com/en/communities/documenting-your-project-with-wikis/adding-or-editing-wiki-pages#adding-or-editing-wiki-pages-locally).


<a id='example-template-file'></a>
# example template file
Your Dart/Flutter project can have an example.md file
A example.mdt is a [TemplateFile] that is used by the
[DocumentationBuilder] to create or override the example.md file in the
example folder of your dart project.

