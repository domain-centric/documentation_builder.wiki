[//]: # (This file was generated from: doc/template/05-Links.mdt using the documentation_builder package on: 2022-01-28 11:13:34.105192.)
<a id='title-attribute'></a>
### Title Attribute
You can specify a title with a [TitleAttribute](https://github.com/domain-centric/documentation_builder/wiki/04-Tags#title-attribute)[TitleAttribute](https://github.com/domain-centric/documentation_builder/wiki/04-Tags#title-attribute)[TitleAttribute](https://github.com/domain-centric/documentation_builder/wiki/04-Tags#title-attribute)[TitleAttribute](https://github.com/domain-centric/documentation_builder/wiki/04-Tags#title-attribute)[MarkdownFileLink](https://github.com/domain-centric/documentation_builder/wiki/05-Links#markdown-file-links)[DartCodeLink](https://github.com/domain-centric/documentation_builder/wiki/05-Links#dart-code-links)
<a id='lib-parser-link-parser-dart-link'></a>You can refer to other parts of the documentation using [Link](https://github.com/domain-centric/documentation_builder/wiki/05-Links#lib-parser-link-parser-dart-link)[Link](https://github.com/domain-centric/documentation_builder/wiki/05-Links#lib-parser-link-parser-dart-link)[TemplateFile](https://github.com/domain-centric/documentation_builder/wiki/03-Markdown-Template-Files#lib-builder-template-builder-dart-templatefile)[DocumentationBuilder](https://github.com/domain-centric/documentation_builder/wiki/01-Documentation-Builder#lib-builder-documentation-builder-dart-documentationbuilder)[Link](https://github.com/domain-centric/documentation_builder/wiki/05-Links#lib-parser-link-parser-dart-link) will not be replaced to a hyperlink when the uri does not exits.
<a id='hyperlink'></a>
### Hyperlink
A complete Hyperlink in Markdown is a text between square brackets []
followed by a Uri between parentheses (),

e.g.: [Search the webt&rsqb;(https://google.com)
<a id='github-project-links'></a>
### GitHub project links
[GitHubProjectLink]s point to a [GitHub](https://github.com/) page of the
current project (assuming it is stored on GitHub).

You can use the following MarkDown:
- [GitHub&rsqb;
- [GitHubWiki&rsqb;
- [GitHubStars&rsqb;
- [GitHubIssues&rsqb;
- [GitHubMilestones&rsqb;
- [GitHubReleases&rsqb;
- [GitHubPullRequests&rsqb;
- [GitHubRaw&rsqb;

You can the following optional attributes:
- suffix: A path suffix e.g. [Github suffix='wiki'&rsqb; is the same as [GithubWiki&rsqb;
- title: An alternative title for the hyperlink. e.g. [GitHubWiki title='Wiki documentation'&rsqb;
<a id='pubdev-project-links'></a>
### PubDev project links
[GitHubProjectLink]s point to a [PubDev](https://pub.dev/) page of the
current project (assuming it is published on PubDev).

You can use the following MarkDown:
- [PubDev&rsqb;
- [PubDevChangeLog&rsqb;
- [PubDevVersions&rsqb;
- [PubDevExample&rsqb;
- [PubDevInstall&rsqb;
- [PubDevScore&rsqb;
- [PubDevLicense&rsqb;

You can the following optional attributes:
- suffix: A path suffix e.g. [PubDev suffix='example'&rsqb; is the same as [PubDevExample&rsqb;
- title: An alternative title for the hyperlink. e.g. [PubDevExample title='Examples'&rsqb;
<a id='pubdev-package-links'></a>
### PubDev package links
A [PubDevPackageLink] links point to a [PubDev](https://pub.dev) package.

The [DocumentationBuilder](https://github.com/domain-centric/documentation_builder/wiki/01-Documentation-Builder#lib-builder-documentation-builder-dart-documentationbuilder) will check if any valid package name
(lower case letter, numbers and underscores) between
square brackets exists as a package on https://pub.dev.

It will be converter to a hyperlink if it exists. e.g.:
- [json_serializable&rsqb; will be replaced by
  [json_serializable&rsqb;(https://pub.dev/packages/json_serializable)
- [none_existent_package] will remain the same.

You can use the optional title attribute, e.g.:
[json_serializable title='Package for json conversion'&rsqb; will be replaced by
[Package for json conversion&rsqb;(https://pub.dev/packages/json_serializable)
<a id='markdown-file-links'></a>
### Markdown file links
A [MarkdownFileLink](https://github.com/domain-centric/documentation_builder/wiki/05-Links#markdown-file-links)[GeneratedFile](https://github.com/domain-centric/documentation_builder/wiki/03-Markdown-Template-Files#lib-builder-template-builder-dart-generatedfile)[DocumentationBuilder](https://github.com/domain-centric/documentation_builder/wiki/01-Documentation-Builder#lib-builder-documentation-builder-dart-documentationbuilder)[GeneratedFile](https://github.com/domain-centric/documentation_builder/wiki/03-Markdown-Template-Files#lib-builder-template-builder-dart-generatedfile)[ProjectFilePath](https://github.com/domain-centric/documentation_builder/wiki/04-Tags#project-file-path-attribute)[DocumentationBuilder](https://github.com/domain-centric/documentation_builder/wiki/01-Documentation-Builder#lib-builder-documentation-builder-dart-documentationbuilder) ignores letter casing.
<a id='dart-code-links'></a>
### Dart code links
A [DartCodeLink](https://github.com/domain-centric/documentation_builder/wiki/05-Links#dart-code-links)[Link](https://github.com/domain-centric/documentation_builder/wiki/05-Links#lib-parser-link-parser-dart-link)[DartFilePath](https://github.com/domain-centric/documentation_builder/wiki/04-Tags#dart-file-path-attribute)[DocumentationBuilder](https://github.com/domain-centric/documentation_builder/wiki/01-Documentation-Builder#lib-builder-documentation-builder-dart-documentationbuilder)[ImportDartDocTag](https://github.com/domain-centric/documentation_builder/wiki/04-Tags#import-dart-documentation-comments-tag)[ImportDartDocTag](https://github.com/domain-centric/documentation_builder/wiki/04-Tags#import-dart-documentation-comments-tag)[Link](https://github.com/domain-centric/documentation_builder/wiki/05-Links#lib-parser-link-parser-dart-link)[Link](https://github.com/domain-centric/documentation_builder/wiki/05-Links#lib-parser-link-parser-dart-link) can not be resolved
<a id='uri-suffix-path-attribute'></a>
### Uri Suffix Path Attribute
[UriSuffixPath](https://github.com/domain-centric/documentation_builder/wiki/05-Links#uri-suffix-path-attribute) is a path that can be appended to a http [Uri]
It may only use valid [Uri] characters

Example: documentation_builder/issues?q=is%3Aissue+is%3Aclosed


 //TODO PREVIOUS_HOME_NEXT LINKS FOR WIKI PAGES