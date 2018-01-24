Yes, we have a VSCode plugin!! 

It lives here: https://github.com/hyperledger/composer-vscode-plugin

With new features and changes going into Composer, it is important to consider the fact that we have this plugin to aid development of Business Networks. Additions/changes to Composer code can break the VSCode plugin- at best a new feature simply will not exist.

## Validating the Plugin

Validation Involves:
- Install VSCode
- Install the plugin
- Import known good/known bad files and check that:
    * Correct errors are shown invalid files
    * No errors shown for valid files