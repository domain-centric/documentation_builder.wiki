[//]: # (This file was generated from: doc/template/06-Badges.mdt using the documentation_builder package on: 2023-09-02 15:54:27.212808.)
<a id='lib-src-parser-badge-parser-dart-badge'></a>[Badge](https://github.com/domain-centric/documentation_builder/wiki/06-Badges#lib-src-parser-badge-parser-dart-badge)s are images with text that inform the user on the technology used in a project and other relevant information such as links to
- code repository
- project license
- documentation
- application stores
- ect...

There are different types of badges. [Badge](https://github.com/domain-centric/documentation_builder/wiki/06-Badges#lib-src-parser-badge-parser-dart-badge)s in [TemplateFile](https://github.com/domain-centric/documentation_builder/wiki/03-Markdown-Template-Files#lib-src-builder-documentation-model-builder-dart-templatefile)s :
- are surrounded by square brackets: []
- start with a ! and a name: e.g.  [!CustomBadge &rsqb;
- may have [Attribute](https://github.com/domain-centric/documentation_builder/wiki/04-Tags#tag-attributes)s after the name

e.g.: [!CustomBadge label='license' message='MIT' color='informational' link='https://github.com/domain-centric/documentation_builder/blob/main/LICENSE' &rsqb;
[![GitHub License](https://img.shields.io/badge/license-MIT-blue)](https://github.com/domain-centric/documentation_builder/blob/main/LICENSE)
<a id='badge-attributes'></a>


## Badge Attributes


<a id='tool-tip-attribute'></a>
### Tool Tip Attribute
A [Badge](https://github.com/domain-centric/documentation_builder/wiki/06-Badges#lib-src-parser-badge-parser-dart-badge) can have a [ToolTipAttribute](https://github.com/domain-centric/documentation_builder/wiki/06-Badges#tool-tip-attribute).
This text becomes visible when hoovering over a [Badge](https://github.com/domain-centric/documentation_builder/wiki/06-Badges#lib-src-parser-badge-parser-dart-badge)

[ToolTipAttribute](https://github.com/domain-centric/documentation_builder/wiki/06-Badges#tool-tip-attribute) example: tooltip='MIT License'


<a id='label-attribute'></a>
### Label Attribute
A [Badge](https://github.com/domain-centric/documentation_builder/wiki/06-Badges#lib-src-parser-badge-parser-dart-badge) can have a [LabelAttribute](https://github.com/domain-centric/documentation_builder/wiki/06-Badges#label-attribute).
The label is the left text of the [Badge](https://github.com/domain-centric/documentation_builder/wiki/06-Badges#lib-src-parser-badge-parser-dart-badge) and is often lower case text

[LabelAttribute](https://github.com/domain-centric/documentation_builder/wiki/06-Badges#label-attribute) example: label='license'


<a id='message-attribute'></a>
### Message Attribute
A [Badge](https://github.com/domain-centric/documentation_builder/wiki/06-Badges#lib-src-parser-badge-parser-dart-badge) can have a [MessageAttribute](https://github.com/domain-centric/documentation_builder/wiki/06-Badges#message-attribute).
The message is the right text of the [Badge](https://github.com/domain-centric/documentation_builder/wiki/06-Badges#lib-src-parser-badge-parser-dart-badge) and can have back color

[MessageAttribute](https://github.com/domain-centric/documentation_builder/wiki/06-Badges#message-attribute) example: text='MIT'


<a id='color-attribute'></a>
### Color Attribute
A [Badge](https://github.com/domain-centric/documentation_builder/wiki/06-Badges#lib-src-parser-badge-parser-dart-badge) can have a [ColorAttribute](https://github.com/domain-centric/documentation_builder/wiki/06-Badges#color-attribute).
The message is the right text of the [Badge](https://github.com/domain-centric/documentation_builder/wiki/06-Badges#lib-src-parser-badge-parser-dart-badge) and can have back color:

The color can be defined in different ways:
As color name:
- brightgreen
- green
- yellowgreen
- yellow
- orange
- red
- blue
- lightgrey
- blueviolet

As name
- success
- important
- critical
- informational (=default)
- inactive

as code:
- ff69b4
- 9cf

[ColorAttribute](https://github.com/domain-centric/documentation_builder/wiki/06-Badges#color-attribute) example: color='important'


<a id='link-attribute'></a>
### Link Attribute
A [Badge](https://github.com/domain-centric/documentation_builder/wiki/06-Badges#lib-src-parser-badge-parser-dart-badge) can have a [LinkAttribute](https://github.com/domain-centric/documentation_builder/wiki/06-Badges#link-attribute).
It is a Uri that points to a web site page.

[MessageAttribute](https://github.com/domain-centric/documentation_builder/wiki/06-Badges#message-attribute) example: uri='https://github.com/domain-centric/documentation_builder/blob/main/LICENSE'
<a id='badge-types'></a>


## Badge types


<a id='custombadge'></a>
### CustomBadge
- **[CustomBadge  tooltip='GitHub License' label='license' message='MIT' link='https://github.com/domain-centric/documentation_builder/blob/main/LICENSE'  &rsqb;**
- Creates a [CustomBadge](https://github.com/domain-centric/documentation_builder/wiki/06-Badges#custombadge) that is defined with customizable [Attribute](https://github.com/domain-centric/documentation_builder/wiki/04-Tags#tag-attributes)s.
- E.g.: [![GitHub License](https://img.shields.io/badge/license-MIT-informational)](https://github.com/domain-centric/documentation_builder/blob/main/LICENSE)
- Attributes:
  - optional [ToolTipAttribute](https://github.com/domain-centric/documentation_builder/wiki/06-Badges#tool-tip-attribute)
  - required [LabelAttribute](https://github.com/domain-centric/documentation_builder/wiki/06-Badges#label-attribute)
  - required [MessageAttribute](https://github.com/domain-centric/documentation_builder/wiki/06-Badges#message-attribute)
  - optional [ColorAttribute](https://github.com/domain-centric/documentation_builder/wiki/06-Badges#color-attribute)
  - required [LinkAttribute](https://github.com/domain-centric/documentation_builder/wiki/06-Badges#link-attribute)


<a id='pubpackagebadge'></a>
### PubPackageBadge
- **[PubPackageBadge&rsqb;**
- Creates a [PubPackageBadge](https://github.com/domain-centric/documentation_builder/wiki/06-Badges#pubpackagebadge) that is defined with customizable [Attribute](https://github.com/domain-centric/documentation_builder/wiki/04-Tags#tag-attributes)s.
- E.g.: [![Pub Package](https://img.shields.io/pub/v/documentation_builder)](https://pub.dev/packages/documentation_builder)
- Attributes:
  - optional [ToolTipAttribute](https://github.com/domain-centric/documentation_builder/wiki/06-Badges#tool-tip-attribute)


<a id='githubbadge'></a>
### GitHubBadge
- **[GitHubBadge&rsqb;**
- Creates a [GitHubBadge](https://github.com/domain-centric/documentation_builder/wiki/06-Badges#githubbadge) that is defined with customizable [Attribute](https://github.com/domain-centric/documentation_builder/wiki/04-Tags#tag-attributes)s.
- E.g.: [![Code Repository](https://img.shields.io/badge/repository-git%20hub-informational)](https://github.com/domain-centric/documentation_builder)
- Attributes:
  - optional [ToolTipAttribute](https://github.com/domain-centric/documentation_builder/wiki/06-Badges#tool-tip-attribute)


<a id='githubwikibadge'></a>
### GitHubWikiBadge
- **[GitHubWikiBadge&rsqb;**
- Creates a [GitHubWikiBadge](https://github.com/domain-centric/documentation_builder/wiki/06-Badges#githubwikibadge) that is defined with customizable [Attribute](https://github.com/domain-centric/documentation_builder/wiki/04-Tags#tag-attributes)s.
- E.g.: [![Github Wiki](https://img.shields.io/badge/documentation-wiki-informational)](https://github.com/domain-centric/documentation_builder/wiki)
- Attributes:
  - optional [ToolTipAttribute](https://github.com/domain-centric/documentation_builder/wiki/06-Badges#tool-tip-attribute)


<a id='githubstarsbadge'></a>
### GitHubStarsBadge
- **[GitHubStarsBadge&rsqb;**
- Creates a [GitHubStarsBadge](https://github.com/domain-centric/documentation_builder/wiki/06-Badges#githubstarsbadge) that is defined with customizable [Attribute](https://github.com/domain-centric/documentation_builder/wiki/04-Tags#tag-attributes)s.
- E.g.: [![GitHub Stars](https://img.shields.io/github/stars/domain-centric/documentation_builder)](https://github.com/domain-centric/documentation_builder/stargazers)
- Attributes:
  - optional [ToolTipAttribute](https://github.com/domain-centric/documentation_builder/wiki/06-Badges#tool-tip-attribute)


<a id='githubissuesbadge'></a>
### GitHubIssuesBadge
- **[GitHubIssuesBadge&rsqb;**
- Creates a [GitHubStarsBadge](https://github.com/domain-centric/documentation_builder/wiki/06-Badges#githubstarsbadge) that is defined with customizable [Attribute](https://github.com/domain-centric/documentation_builder/wiki/04-Tags#tag-attributes)s.
- E.g.: [![GitHub Issues](https://img.shields.io/github/issues/domain-centric/documentation_builder)](https://github.com/domain-centric/documentation_builder/issues)
- Attributes:
  - optional [ToolTipAttribute](https://github.com/domain-centric/documentation_builder/wiki/06-Badges#tool-tip-attribute)


<a id='githubpullrequestsbadge'></a>
### GitHubPullRequestsBadge
- **[GitHubPullRequestsBadge&rsqb;**
- Creates a [GitHubPullRequestsBadge](https://github.com/domain-centric/documentation_builder/wiki/06-Badges#githubpullrequestsbadge) that is defined with customizable [Attribute](https://github.com/domain-centric/documentation_builder/wiki/04-Tags#tag-attributes)s.
- E.g.: [![GitHub Pull Requests](https://img.shields.io/github/issues-pr/domain-centric/documentation_builder)](https://github.com/domain-centric/documentation_builder/pull)
- Attributes:
  - optional [ToolTipAttribute](https://github.com/domain-centric/documentation_builder/wiki/06-Badges#tool-tip-attribute)


<a id='githublicensebadge'></a>
### GitHubLicenseBadge
- **[GitHubLicenseBadge&rsqb;**
- Creates a [GitHubLicenseBadge](https://github.com/domain-centric/documentation_builder/wiki/06-Badges#githublicensebadge) that is defined with customizable [Attribute](https://github.com/domain-centric/documentation_builder/wiki/04-Tags#tag-attributes)s.
- E.g.: [![GitHub License](https://img.shields.io/badge/license-MIT-informational)](https://github.com/domain-centric/documentation_builder/blob/main/LICENSE)
- Attributes:
  - optional [ToolTipAttribute](https://github.com/domain-centric/documentation_builder/wiki/06-Badges#tool-tip-attribute)
  - optional [LicenseTypeAttributeRule]
