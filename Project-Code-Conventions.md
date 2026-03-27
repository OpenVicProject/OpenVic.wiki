## Name Conventions
#### Terms
- <code name="PascalCase">PascalCase</code>: First letter of each word is uppercase with no underscore between the words. e.g. `HelloWorld`
- <code name="camelCase">camelCase</code>: First letter of each word is uppercase except for the first word with no underscore between the words. e.g. `helloWorld`
- <code name="snake_case">snake_case</code>: Only lowercase characters, each word is separated by an underscore `_`. e.g. `hello_world`
- <code name="CAPITAL_SNAKE_CASE">CAPITAL_SNAKE_CASE</code>: Only uppercase characters, each word is separated by an underscore `_`. e.g. `HELLO_WORLD`

### Files
|Type  |File Suffix|Convention|Example|
|------|:---------:|----------|-------|
|<div name="Header">Header</div>|`.hpp`     |Named after the primary class/struct/enum for the header, else minimal [`PascalCase`](#PascalCase) describing its purpose. | [`ArgumentParser.hpp`](https://github.com/OpenVicProject/OpenVic/blob/master/extension/src/openvic-extension/core/ArgumentParser.hpp), [`Bind.hpp`](https://github.com/OpenVicProject/OpenVic/blob/master/extension/src/openvic-extension/core/Bind.hpp)
|<div name="Source">Source</div>|`.cpp`     |Named after the primary class/struct/enum for the header, else named after its related header. | [`ArgumentParser.cpp`](https://github.com/OpenVicProject/OpenVic/blob/master/extension/src/openvic-extension/core/ArgumentParser.cpp)

### Classes/Structs
|Type|Type Description|Convention|Example|
|----|----------------|----------|-------|
|
