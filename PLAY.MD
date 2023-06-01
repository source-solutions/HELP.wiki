### PLAY
***
<code><b>PLAY</b> <var>mml_string_1</var><b>[,</b> <var>mml_string_2</var>[, ... <var>mml_string_8<var>]</code>

Plays the tune defined by the Music Macro Language ([MML](MML)) strings <code><var>mml_string_1</var>, ...</code>.

#### Parameters
* <code><var>mml_string_1</var>...<var>mml_string_8</var></code> are string expressions in MML.
* At least one parameter must be provided and the statement must not end in a comma.

#### Errors
* <var>mml_string</var> has a numeric value: <samp>Type mismatch</samp>.
* <var>mml_string</var> has errors in the MML: <samp>Syntax error</samp>.

