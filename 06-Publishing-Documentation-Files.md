[//]: # (This file was generated from: doc/template/06-Publishing-Documentation-Files.mdt using the documentation_builder package on: 2021-09-16 10:23:42.245686.)
You need to publish the [GeneratedMarkdownFile]s to make them available for reading on web pages.
The following paragraphs will explain how.

## Publishing none wiki pages
[MarkDownFile]s that are not [WikiTemplateFile]s are published:
- on https://github.com: by committing and pushing the files to [GitHub](https://github.com) using 'git commit' and 'git push' commands
- on https://pub.dev: by publishing your project to [PubDev](https://pub.dev) using 'dart pub publish' or 'flutter pub publish' commands

## Cloning wiki pages
Before you can publish the wiki files to [GitHub](https://github.com), you must first clone the wiki pages into your local project. You only have to do this the first time:
- Create a wiki page on your github project:
  - Open in browser: https://github.com/<user name>/<Project>/wiki
  - Click New Page button
  - Edit page (add some dummy title and text)
  - Click Save page
- Clone the wiki pages in your local project
  - Open the command line and go to your project (e.g.: C:\Users\myName\AndroidStudioProjects\my_project)
  - Go into the doc directory (this directory was already created when making the template files)
  - Enter command: git clone https://github.com/<user name>/<Project>.wiki.git (you can also find the clone url on the bottom right of the github wiki pages)

You can now generate the documentation files (see...). The wiki pages will be stored in the doc/<>project_name>.wiki directory.

## Publishing wiki pages
You can push newly generated wiki pages to GitHub:
  - Open the command Line
  - Go into the doc/<>project_name>.wiki directory
  - Enter command:
    - git add *.*
    - git commit -m "Generated on:<date time>"
    - git push -u origin master (a pop up page may appear for authorisation)
