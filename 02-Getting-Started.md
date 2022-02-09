[//]: # (This file was generated from: doc/template/02-Getting-Started.mdt using the documentation_builder package on: 2022-02-09 13:56:35.083839.)
- Read the [Wiki documentation](https://github.com/domain-centric/documentation_builder/wiki)
- [Install the documentation_builder package](https://pub.dev/packages/documentation_builder/install) in your project
- Add a build.yaml file to the root of your project with the following lines (merge lines if build.yaml file already exists):
```<a id='read-about-build-yaml-at-https-pub-dev-packages-build-config'></a>

# Read about `build.yaml` at https://pub.dev/packages/build_config
<a id='the-following-in-needed-for-documentation-builder-see-https-pub-dev-packages-documentation-builder'></a>

# The following in needed for documentation_builder, see https://pub.dev/packages/documentation_builder

targets:
  $default:
    sources:
      - doc/**
      - lib/**
      - bin/**
      - test/**
      - pubspec.*
      - $package$
```
- Create 'doc/template' directories in the root of your project
- [Create markdown template files](https://github.com/domain-centric/documentation_builder/wiki/03-Markdown-Template-Files) in the "doc/template" directory ([see examples](https://github.com/domain-centric/documentation_builder/wiki/09-Examples))
- [Generate the documentation files](https://github.com/domain-centric/documentation_builder/wiki/07-Generating-Documentation-Files)
- [Publish the documentation files](https://github.com/domain-centric/documentation_builder/wiki/08-Publishing-Documentation-Files)