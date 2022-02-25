[//]: # (This file was generated from: doc/template/03-Markdown-Template-Files.mdt using the documentation_builder package on: 2022-02-25 15:26:36.063334.)
<a id='lib-src-builder-template-builder-dart-templatefile'></a>[TemplateFile](https://github.com/domain-centric/documentation_builder/wiki/03-Markdown-Template-Files#lib-src-builder-template-builder-dart-templatefile)s are text files with that can contain:
- [Markdown](https://www.markdownguide.org/cheat-sheet/) text
- [Tag](https://github.com/domain-centric/documentation_builder/wiki/04-Tags#lib-src-parser-tag-parser-dart-tag)s
- [Link](https://github.com/domain-centric/documentation_builder/wiki/05-Links#lib-src-parser-link-parser-dart-link)s
- [Badge](https://github.com/domain-centric/documentation_builder/wiki/06-Badges#lib-src-parser-badge-parser-dart-badge)s

[TemplateFile](https://github.com/domain-centric/documentation_builder/wiki/03-Markdown-Template-Files#lib-src-builder-template-builder-dart-templatefile)s are converted to [GeneratedFile](https://github.com/domain-centric/documentation_builder/wiki/03-Markdown-Template-Files#lib-src-builder-template-builder-dart-generatedfile)s.
[TemplateFile](https://github.com/domain-centric/documentation_builder/wiki/03-Markdown-Template-Files#lib-src-builder-template-builder-dart-templatefile)s are stored stored in the doc/template folders in the
root of the project.


<a id='lib-src-builder-template-builder-dart-markdowntemplatefile'></a>[MarkdownTemplateFile](https://github.com/domain-centric/documentation_builder/wiki/03-Markdown-Template-Files#lib-src-builder-template-builder-dart-markdowntemplatefile)s are [TemplateFile](https://github.com/domain-centric/documentation_builder/wiki/03-Markdown-Template-Files#lib-src-builder-template-builder-dart-templatefile)s that have a MarkDownTemplate (.mdt) extension.


<a id='lib-src-builder-template-builder-dart-generatedfile'></a>The [DocumentationBuilder](https://github.com/domain-centric/documentation_builder/wiki/01-Documentation-Builder#lib-src-builder-documentation-builder-dart-documentationbuilder) converts [TemplateFile](https://github.com/domain-centric/documentation_builder/wiki/03-Markdown-Template-Files#lib-src-builder-template-builder-dart-templatefile)s to [GeneratedFile](https://github.com/domain-centric/documentation_builder/wiki/03-Markdown-Template-Files#lib-src-builder-template-builder-dart-generatedfile)s.
It will replace the following with generated text:
- [Tag](https://github.com/domain-centric/documentation_builder/wiki/04-Tags#lib-src-parser-tag-parser-dart-tag)s
- [Link](https://github.com/domain-centric/documentation_builder/wiki/05-Links#lib-src-parser-link-parser-dart-link)s
- [Badge](https://github.com/domain-centric/documentation_builder/wiki/06-Badges#lib-src-parser-badge-parser-dart-badge)s

[GeneratedFile](https://github.com/domain-centric/documentation_builder/wiki/03-Markdown-Template-Files#lib-src-builder-template-builder-dart-generatedfile)s may have a different file extensions.
e.g. [MarkdownTemplateFile](https://github.com/domain-centric/documentation_builder/wiki/03-Markdown-Template-Files#lib-src-builder-template-builder-dart-markdowntemplatefile) (with .mdt extension) will typically be translated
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

A README.mdt is a [TemplateFile](https://github.com/domain-centric/documentation_builder/wiki/03-Markdown-Template-Files#lib-src-builder-template-builder-dart-templatefile) that is used by the [DocumentationBuilder](https://github.com/domain-centric/documentation_builder/wiki/01-Documentation-Builder#lib-src-builder-documentation-builder-dart-documentationbuilder)
to create or override the README.md file in the root of your dart project.
The README.mdt file is stored in the doc/template folders in the root of the
project


<a id='changelog-template-file'></a>
# CHANGELOG template file
A CHANGELOG.md is a log or record of all notable changes made to a project.
To support tools that parse CHANGELOG.md, use the following format:
- Each version has its own section with a heading.
- The version headings are either a chapter (#) or a paragraph (##).
- The version heading text contains a package version number, optionally prefixed with “v”.

A CHANGELOG.mdt is a [TemplateFile](https://github.com/domain-centric/documentation_builder/wiki/03-Markdown-Template-Files#lib-src-builder-template-builder-dart-templatefile) that is used by the [DocumentationBuilder](https://github.com/domain-centric/documentation_builder/wiki/01-Documentation-Builder#lib-src-builder-documentation-builder-dart-documentationbuilder)
to create or override the CHANGELOG.md file in the root of your dart project.

A CHANGELOG.mdt file can contain the [TODO CHANGELOG_TAG] which will generate the
versions assuming you are using GitHub and mark very version as a milestone.
The CHANGELOG.mdt file is stored in the doc/template folders in the root
of the project


<a id='license-template-file'></a>
# LICENSE template file
Public repositories on GitHub are often used to share open source software.
For your repository to truly be open source, you'll need to license it so
that others are free to use, change, and distribute the software.

Public repositories on GitHub are often used to share open source software.
For your repository to truly be open source, you'll need to license it so
that others are free to use, change, and distribute the software.

A LICENSE.mdt is a [TemplateFile](https://github.com/domain-centric/documentation_builder/wiki/03-Markdown-Template-Files#lib-src-builder-template-builder-dart-templatefile) that is used by the [DocumentationBuilder](https://github.com/domain-centric/documentation_builder/wiki/01-Documentation-Builder#lib-src-builder-documentation-builder-dart-documentationbuilder)
to create or override the LICENSE.md file in the root of your dart project.

A LICENSE.mdt file can contain the [MitLicenseTag](https://github.com/domain-centric/documentation_builder/wiki/04-Tags#mit-license-tag) which will generate
a [MIT License](https://opensource.org/licenses/MIT) with up to date year.


<a id='wiki-template-files'></a>
# Wiki template files
Project's that are stored in [Github](https://github.com/) can have wiki pages.
[Github](https://github.com/) wiki pages are [TemplateFile](https://github.com/domain-centric/documentation_builder/wiki/03-Markdown-Template-Files#lib-src-builder-template-builder-dart-templatefile)s.
See [Github Wiki pages](https://docs.github.com/en/communities/documenting-your-project-with-wikis/about-wikis)
for more information.

Any [TemplateFile](https://github.com/domain-centric/documentation_builder/wiki/03-Markdown-Template-Files#lib-src-builder-template-builder-dart-templatefile) is considered to be a Wiki Template File when:
- Its name is: Home.mdt This is the wiki landing page which often contains a [TableOfContentTag]
- Its name starts with 2 digits, and has a .mdt extension (e.g.: 02-Getting-Started.mdt)

Note that spaces are replaced with - in the file name, and vice versa for the title.

All generated [WikiFile](https://github.com/domain-centric/documentation_builder/wiki/03-Markdown-Template-Files#wiki-template-files)s are stored in the ../<project name&gt;.wiki directory (next to your project folder).
This directory is a clone of the [GitHub wiki repository](https://docs.github.com/en/communities/documenting-your-project-with-wikis/adding-or-editing-wiki-pages#adding-or-editing-wiki-pages-locally).


<a id='example-template-file'></a>
# example template file
Your Dart/Flutter project can have an example.md file
A example.mdt is a [TemplateFile](https://github.com/domain-centric/documentation_builder/wiki/03-Markdown-Template-Files#lib-src-builder-template-builder-dart-templatefile) that is used by the
[DocumentationBuilder](https://github.com/domain-centric/documentation_builder/wiki/01-Documentation-Builder#lib-src-builder-documentation-builder-dart-documentationbuilder) to create or override the example.md file in the
example folder of your dart project.
The example.mdt file is stored in the doc/template folders in the root of
the project

