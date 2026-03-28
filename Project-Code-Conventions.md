### Name Conventions
<table>
<tr>
<th>Type</th>
<th></th>
<th>Convention</th>
<th>Example</th>
</tr>

<tr>
<th colspan="4"><h4>Files</h4></th>
</tr>

<tr>
<th/>
<th>File Suffix</th>
<th/>
<th/>
</tr>

<tr name="C++-Header">
<td>C++ Header</td>
<td align="center"><code>.hpp</code></td>
<td>Named after the primary <a href="#Class">class</a>/<a href="#Struct">struct</a>/<a href="#Enum-Name">enum</a> for the header, else minimal <a href="#PascalCase"><code>PascalCase</code></a> describing its purpose.</td>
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

<tr>
<th colspan="4"><h4>C++ Concepts</h4></th>
</tr>

<tr>
<th/>
<th>Notes</th>
<th/>
<th/>
</tr>

<tr name="Class">
<td>Class</td>
<td/>
<td>Minimal <a href="#PascalCase"><code>PascalCase</code></a> describing the class' purpose.</td>
<td><code>class&nbsp;ArgumentParser</code></td>
</tr>

<tr name="Struct">
<td>Struct</td>
<td/>
<td>Minimal <a href="#PascalCase"><code>PascalCase</code></a> describing the struct's purpose.</td>
<td><code>struct&nbsp;TopBar</code></td>
</tr>

<tr name="Enum-Name">
<td>Enum&nbsp;Name</td>
<td/>
<td>Minimal <a href="#PascalCase"><code>PascalCase</code></a> describing the enum's purpose.</td>
<td><code>enum&nbsp;BudgetType</code></td>
</tr>

<tr name="Enum-Value">
<td>Enum&nbsp;Value</td>
<td/>
<td>Minimal <a href="#CAPITAL_SNAKE_CASE"><code>CAPITAL_SNAKE_CASE</code></a> describing the enum's value, prefixed with the enum's type.</td>
<td><code>enum&nbsp;BudgetType&nbsp;{&nbsp;BUDGET_TYPE_EXPENSES&nbsp;};</code></td>
</tr>

<tr name="Function">
<td>Function/Method</td>
<td/>
<td>Minimal <a href="#snake_case"><code>snake_case</code></a> describing the function's purpose.</td>
<td><code>godot::Variant::Type&nbsp;get_type()&nbsp;const</code></td>
</tr>

<tr name="Private-Function">
<td>Private&nbsp;Function/Method</td>
<td>Includes functions not bound for Godot.</td>
<td>Minimal <a href="#snake_case"><code>snake_case</code></a> describing the function's purpose, prefixed with an underscore (<code>_</code>).</td>
<td><code>static&nbsp;godot::Variant&nbsp;_get_empty_value_for(godot::Variant::Type&nbsp;p_type)</code></td>
</tr>

<tr name="Macro">
<td>Macro</td>
<td/>
<td>Minimal <a href="#CAPITAL_SNAKE_CASE"><code>CAPITAL_SNAKE_CASE</code></a> describing the macro's purpose, prefixed with <code>OV_</code>.</td>
<td><code>OV_BIND_METHOD</code></td>
</tr>

<tr name="Constant">
<td>Constant</td>
<td/>
<td>Minimal <a href="#snake_case"><code>snake_case</code></a> describing the constant's purpose.</td>
<td><code>value_placeholder</code></td>
</tr>

<tr name="Variable">
<td>Variable</td>
<td/>
<td>Minimal <a href="#snake_case"><code>snake_case</code></a> describing the variable's purpose.</td>
<td><code>max_height</code></td>
</tr>

<tr name="Template-Typename">
<td>Template Typename</td>
<td/>
<td>Either <code>T</code> or minimal <a href="#PascalCase"><code>PascalCase</code></a> describing the typename's purpose, suffixed with a <code>T</code></td>
<td><code>template&lt;typename&nbsp;ToT,&nbsp;typename&nbsp;FromT&gt;</code></td>
</tr>
</table>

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