[//]: # (This file was generated from: doc/template/06-Badges.mdt using the documentation_builder package on: 2021-10-06 20:31:48.007873.)
<a id='lib-parser-badge-parser-dart-badge'></a>[Badge]s are images with text that inform the user on the technology used in a project and other relevant information such as links to
- code repository
- project licence
- documentation
- application stores
- ect...

There are different types of badges. [Badge]s in [TemplateFile]s :
- are surrounded by square brackets: []
- start with a name: e.g.  [Badge &rsqb;
- may have [Attribute]s after the name

e.g.: [Badge label='license' message='MIT' color='informational' link='https://github.com/efficientyboosters/documentation_builder/blob/main/LICENSE' &rsqb;
[![GitHub License](https://img.shields.io/badge/license-MIT-blue)](https://github.com/efficientyboosters/documentation_builder/blob/main/LICENSE)
<a id='badge-attributes'></a>


## Badge Attributes


<a id='tool-tip-attribute'></a>
### Tool Tip Attribute
A [Badge] can have a [ToolTipAttribute].
This text becomes visible when hoovering over a [Badge]

[ToolTipAttribute] example: tooltip='MIT License'


<a id='label-attribute'></a>
### Label Attribute
A [Badge] can have a [LabelAttribute].
The label is the left text of the [Badge] and is often lower case text

[LabelAttribute] example: label='license'


<a id='message-attribute'></a>
### Message Attribute
A [Badge] can have a [MessageAttribute].
The message is the right text of the [Badge] and can have back color

[MessageAttribute] example: text='MIT'


<a id='color-attribute'></a>
### Color Attribute
A [Badge] can have a [ColorAttribute].
The message is the right text of the [Badge] and can have back color:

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

[ColorAttribute] example: color='important'


<a id='link-attribute'></a>
### Link Attribute
A [Badge] can have a [LinkAttribute].
It is a Uri that points to a web site page.

[MessageAttribute] example: uri='https://github.com/efficientyboosters/documentation_builder/blob/main/LICENSE'
<a id='badge-types'></a>


## Badge types


<a id='custombadge'></a>
### CustomBadge
- **[CustomBadge  tooltip='GitHub License' label='license' message='MIT' link='https://github.com/efficientyboosters/documentation_builder/blob/main/LICENSE'  &rsqb;**
- Creates a CustomBadge that is defined with customizable [Attribute]s.
- E.g.: [![GitHub License](https://img.shields.io//badge/license-MIT-informational)](https://github.com/efficientyboosters/documentation_builder/blob/main/LICENSE)
- Attributes:
  - optional [ToolTipAttribute]
  - required [LabelAttribute]
  - required [MessageAttribute]
  - optional [ColorAttribute]
  - required [LinkAttribute]
