## Introduction
OpenSCAD's new Scintilla Editor is now having new lexer named ScadLexer that is made by using QScintilla class QsciLexerCustom which has been designed specifically for writing custom lexers and lexertl, a lexical analysis generator. Previously, CPP lexer was being used by Scintilla Editor of OpenSCAD, but it was causing some problems as it was originally meant for CPP language which is far bigger than SCAD language of OpenSCAD. 

## Syntax Highlighting
Ben Hanson's lexertl tool is reliable and highly flexible that generates the state machine from the defined lexer rules, and return the list of tokens, each with unique ID, that could be used by QScintilla lexer custom class to highlight as syntax highlighting in the Editor.  
OpenSCAD's Scintilla editor has a number of syntax highlighting color schemes, and user may even add its own color scheme by inserting his own json file in ColorSchemes/Editor/ folder in OpenSCAD.  https://github.com/openscad/openscad/tree/master/color-schemes/editor

## Folding
Due to new ScadLexer, we were able to fold the code at each block start and ending with braces '{' and '}', at square brackets '[' and ']'. 
The multiline comments will also get folded. 

## Auto-Indentation
The indentation at each block started with '{' and ending with '}' will be inserted automatically.

## Auto Scroll to Compilation error.
In case of any error, the cursor will be positioned that error position and window will be scrolled to show error in front of you, when required.

## Adding the custom toolbar iconset
Now the user can add his own iconset by just dropping the folder of icons for dark and light theme in Images/ folder of OpenSCAD code. By putting the folder of iconset, an option with name of folder will be added automatically in Preferences' icons window, from where the user can change the toolbar icons. the The flaticons is the default iconset.
