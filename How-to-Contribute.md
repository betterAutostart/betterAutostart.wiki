# General

First fork the repository to your own account:

`git remote add fork https://github.com/[YOUR_USERNAME]/betterAutostart.git`


After forking the repository to your own GitHub, create a new branch named the following:
- If you want to contribute code: FEATURENAME_feature or FIXNAME_bugfix
- If you want to add/edit a translation, name it: LANGUAGECODE_translation


After contributing, publish the branch to your fork using the following command:

`git push fork my-branch`

Now you have implemented your feature or fixed a bug, push it to your fork and open a Pull Request.


# Code

Only fix issues and implement feature request's within the Issues tab which have the label ["Approved"](https://github.com/Erijl/betterAutostart/labels/approved), else there is no guarantee I will accept the PR.
Every addition which wants to be made needs to be listed in the Issues tab first, and Approved.

# Language


## Editing existing language

To edit the translation of an already existing language.JSON, simply edit the file, commit & push the changes to your branch, pull the master and create a PR.


## Adding a new translation

To add a new translation, duplicate the "example.JSON" file and rename it to the short language code of the language you want to add (for example: English = en, German = de). Change the content of the file, commit & push the changes to your branch, pull the master and create a PR.

If you completed the whole translation, don't forget to set active = 1, so it shows up in the dropdown.