## Outline

The integrated text editor improved quite a bit recently but there's still a number of features missing that are often requested and would make editing bigger projects easier.

## Details

This project is about adding more IDE style features to the OpenSCAD editor. Some of those features have already a prototype implementation so those would require review of the existing code continue from there.

Examples for useful features:
* Multi-file editing
* Context sensitive help / autocomplete while typing code
* Simple changing of values / numbers via mouse
* Better integration with the parser (error reporting, jump to definitions, ...)

The main challenge is to select just a small number of features but implement those in a way that really improves the usage. Ideally this involves making different prototypes and including feedback from the user community.

## Expected Outcome

* Improved text editing experience for OpenSCAD users

## Project Properties

### Skills

* Programming language is C++
* GUI programming with the Qt framework

### Difficulty

Medium

## Additional Information

Links:
* Prototype for Autocomplete/Call-Tips https://github.com/openscad/openscad/pull/905
* Patches for Abbreviations feature http://forum.openscad.org/Abbreviations-td17583.html
