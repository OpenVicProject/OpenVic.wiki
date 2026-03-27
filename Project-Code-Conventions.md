## Name Conventions
#### Terms
<table>
<tr>
<th>Type</th>
<th>Description</th>
<th>Example</th>
</tr>

<tr name="PascalCase">
<td><code>PascalCase</code></td>
<td>First letter of each word is uppercase with no underscore between the words.</td>
<td><code>HelloWorld</code></td>
</tr>

<tr name="camelCase">
<td><code>camelCase</code></td>
<td>First letter of each word is uppercase except for the first word with no underscore between the words.</td>
<td><code>helloWorld</code></td>
</tr>

<tr name="snake_case">
<td><code>snake_case</code></td>
<td>Only lowercase characters, each word is separated by an underscore <code>_</code>.</td>
<td><code>hello_world</code></td>
</tr>

<tr name="CAPITAL_SNAKE_CASE">
<td><code>CAPITAL_SNAKE_CASE</code></td>
<td>Only uppercase characters, each word is separated by an underscore <code>_</code>.</td>
<td><code>HELLO_WORLD</code></td>
</tr>
</table>

### Files
<table>
<tr>
<th>Type</th>
<th align="center">File Suffix</th>
<th>Convention</th>
<th>Example</th>
</tr>

<tr name="C++-Header">
<td>C++ Header</td>
<td align="center"><code>.hpp</code></td>
<td>Named after the primary class/struct/enum for the header, else minimal <a href="#PascalCase"><code>PascalCase</code></a> describing its purpose.</td>
<td>
<a href="https://github.com/OpenVicProject/OpenVic/blob/master/extension/src/openvic-extension/core/ArgumentParser.hpp"><code>ArgumentParser.hpp</code></a>,
<a href="https://github.com/OpenVicProject/OpenVic/blob/master/extension/src/openvic-extension/core/Bind.hpp"><code>Bind.hpp</code></a>
</td>
</tr>

<tr name="C++ Source">
<td>C++ Source</td>
<td align="center"><code>.cpp</code></td>
<td>Named after its related <a href="#C++-Header">header</a>, else minimal <a href="#PascalCase"><code>PascalCase</code></a> describing its purpose.</td>
<td>
<a href="https://github.com/OpenVicProject/OpenVic/blob/master/extension/src/openvic-extension/core/ArgumentParser.cpp"><code>ArgumentParser.cpp</code></a>
</td>
</tr>

<tr name="Scene">
<td>Scene</td>
<td align="center"><code>.tscn</code></td>
<td>Minimal <a href="#PascalCase"><code>PascalCase</code></a> describing the scene's purpose.</td>
<td>
<a href="https://github.com/OpenVicProject/OpenVic/blob/master/game/src/UI/GameMenu/GameMenu/GameMenu.tscn"><code>GameMenu.tscn</code></a>
</td>
</tr>

<tr name="GDScript-Source">
<td>GDScript Source</td>
<td align="center"><code>.gd</code></td>
<td>Named after its related <a href="#Scene">scene</a>, else minimal <a href="#PascalCase"><code>PascalCase</code></a> describing the class' purpose.</td>
<td>
<a href="https://github.com/OpenVicProject/OpenVic/blob/master/game/src/UI/GameMenu/GameMenu/GameMenu.gd"><code>GameMenu.gd</code></a>,
<a href="https://github.com/OpenVicProject/OpenVic/blob/master/game/src/UI/GameMenu/OptionMenu/MonitorDisplaySelector.gd"><code>MonitorDisplaySelector.gd</code></a>
</td>
</tr>

<tr name="GDShader">
<td>GDShader</td>
<td align="center"><code>.gdshader</code></td>
<td>Minimal <a href="#snake_case"><code>snake_case</code></a> describing the shader's purpose.</td>
<td>
<a href="https://github.com/OpenVicProject/OpenVic/blob/master/game/src/Model/unit_colours.gdshader"><code>unit_colours.gdshader</code></a>
</td>
</tr>
</table>

### Classes/Structs
Classes and structs should generally use [`PascalCase`](#PascalCase).

##### Class/Struct Exceptions
<table>
<tr>
<th>Exception Type</th>
<th>Exception Description</th>
<th>Convention</th>
</tr>

<tr>
</tr>
</table>

