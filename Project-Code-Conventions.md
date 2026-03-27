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

<tr name="Header">
<td>Header</td>
<td align="center"><code>.hpp</code></td>
<td>Named after the primary class/struct/enum for the header, else minimal <a href="#PascalCase"><code>PascalCase</code></a> describing its purpose.</td>
<td>
<a href="https://github.com/OpenVicProject/OpenVic/blob/master/extension/src/openvic-extension/core/ArgumentParser.hpp"><code>ArgumentParser.hpp</code></a>,
<a href="https://github.com/OpenVicProject/OpenVic/blob/master/extension/src/openvic-extension/core/Bind.hpp"><code>Bind.hpp</code></a>
</td>
</tr>

<tr name="Source">
<td>Source</td>
<td align="center"><code>.cpp</code></td>
<td>Named after its related header, else minimal <a href="#PascalCase"><code>PascalCase</code></a> describing its purpose.</td>
<td>
<a href="https://github.com/OpenVicProject/OpenVic/blob/master/extension/src/openvic-extension/core/ArgumentParser.cpp"><code>ArgumentParser.cpp</code></a>
</td>
</tr>
</table>

### Classes/Structs
<table>
<tr>
<th>Type</th>
<th>Type Description</th>
<th>Convention</th>
<th>Example</th>
</tr>
</table>

