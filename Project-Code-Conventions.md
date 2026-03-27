## Name Conventions
#### Terms
<table>
<tr>
<th>Type</th>
<th>Description</th>
<th>Example</th>
</tr>

<tr name="PascalCase">
<td><code name="">PascalCase</code></td>
<td>First letter of each word is uppercase with no underscore between the words.</td>
<td><code>HelloWorld</code></td>
</tr>

<tr name="camelCase">
<td><code name="">camelCase</code></td>
<td>First letter of each word is uppercase except for the first word with no underscore between the words.</td>
<td><code>helloWorld</code></td>
</tr>

<tr name="snake_case">
<td><code name="">snake_case</code></td>
<td>Only lowercase characters, each word is separated by an underscore <code>_</code>.</td>
<td><code>hello_world</code></td>
</tr>

<tr name="CAPITAL_SNAKE_CASE">
<td><code name="">CAPITAL_SNAKE_CASE</code></td>
<td>Only uppercase characters, each word is separated by an underscore <code>_</code>.</td>
<td><code>HELLO_WORLD</code></td>
</tr>
</table>

### Files
|Type  |File Suffix|Convention|Example|
|------|:---------:|----------|-------|
|<div name="Header">Header</div>|`.hpp`     |Named after the primary class/struct/enum for the header, else minimal [`PascalCase`](#PascalCase) describing its purpose. | [`ArgumentParser.hpp`](https://github.com/OpenVicProject/OpenVic/blob/master/extension/src/openvic-extension/core/ArgumentParser.hpp), [`Bind.hpp`](https://github.com/OpenVicProject/OpenVic/blob/master/extension/src/openvic-extension/core/Bind.hpp)
|<div name="Source">Source</div>|`.cpp`     |Named after the primary class/struct/enum for the header, else named after its related header. | [`ArgumentParser.cpp`](https://github.com/OpenVicProject/OpenVic/blob/master/extension/src/openvic-extension/core/ArgumentParser.cpp)

### Classes/Structs
|Type|Type Description|Convention|Example|
|----|----------------|----------|-------|

