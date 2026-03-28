> [!NOTE]
> If anything in this specific repository is found to be breaking these conventions, and the issue has not been previously reported to [our issue tracker](https://github.com/OpenVicProject/OpenVic/issues), submit [a new issue](https://github.com/OpenVicProject/OpenVic/issues/new) describing where and how the convention is being broken.

## File Requirements
- Encode as UTF-8.
- Use tabs for indentation.
- Use LF for end-of-line sequences.

## Name Conventions
The guideline for names should be the shortest possible to describe the object's purpose, intent, or content without being ambiguous or being confused for something else.

#### Acronyms
Acronyms in [`PascalCase`](#PascalCase) should be uppercase like `PNG`.<br>
Acronyms in [`snake_case`](#snake_case) should be lowercase like `png`.<br>
Acronyms in [`CAPITAL_SNAKE_CASE`](#snake_case) should be uppercase like `PNG`.<br>
Acronyms in [`camelCase`](#camelCase) should be lowercase like `png` as the first word, and uppercase otherwise like `PNG`.

### Case Convention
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
<td>Named after the primary <a href="#C++-Class">class</a>/<a href="#C++-Struct">struct</a>/<a href="#C++-Enum-Name">enum</a> for the header, else <a href="#PascalCase"><code>PascalCase</code></a> describing its purpose.</td>
<td>
<a href="https://github.com/OpenVicProject/OpenVic/blob/master/extension/src/openvic-extension/core/ArgumentParser.hpp"><code>ArgumentParser.hpp</code></a>,
<a href="https://github.com/OpenVicProject/OpenVic/blob/master/extension/src/openvic-extension/core/Bind.hpp"><code>Bind.hpp</code></a>
</td>
</tr>

<tr name="C++ Source">
<td>C++ Source</td>
<td align="center"><code>.cpp</code></td>
<td>Named after its related <a href="#C++-Header">header</a>, else <a href="#PascalCase"><code>PascalCase</code></a> describing its purpose.</td>
<td>
<a href="https://github.com/OpenVicProject/OpenVic/blob/master/extension/src/openvic-extension/core/ArgumentParser.cpp"><code>ArgumentParser.cpp</code></a>
</td>
</tr>

<tr name="Godot-Scene">
<td>Godot Scene</td>
<td align="center"><code>.tscn</code></td>
<td><a href="#PascalCase"><code>PascalCase</code></a> describing the scene's purpose.</td>
<td>
<a href="https://github.com/OpenVicProject/OpenVic/blob/master/game/src/UI/GameMenu/GameMenu/GameMenu.tscn"><code>GameMenu.tscn</code></a>
</td>
</tr>

<tr name="GDScript-Source">
<td>GDScript Source</td>
<td align="center"><code>.gd</code></td>
<td>Named after its related <a href="#Scene">scene</a>, else <a href="#PascalCase"><code>PascalCase</code></a> describing the class' purpose.</td>
<td>
<a href="https://github.com/OpenVicProject/OpenVic/blob/master/game/src/UI/GameMenu/GameMenu/GameMenu.gd"><code>GameMenu.gd</code></a>,
<a href="https://github.com/OpenVicProject/OpenVic/blob/master/game/src/UI/GameMenu/OptionMenu/MonitorDisplaySelector.gd"><code>MonitorDisplaySelector.gd</code></a>
</td>
</tr>

<tr name="GDShader">
<td>GDShader</td>
<td align="center"><code>.gdshader</code></td>
<td><a href="#snake_case"><code>snake_case</code></a> describing the shader's purpose.</td>
<td>
<a href="https://github.com/OpenVicProject/OpenVic/blob/master/game/src/Model/unit_colours.gdshader"><code>unit_colours.gdshader</code></a>
</td>
</tr>

<tr name="Godot-Resource">
<td>Godot Resource</td>
<td align="center"><code>.tres</code></td>
<td><a href="#snake_case"><code>snake_case</code></a> describing the resource's content/purpose.</td>
<td>
<a href="https://github.com/OpenVicProject/OpenVic/blob/master/game/assets/graphics/theme/options_menu.tres"><code>options_menu.tres</code></a>
</td>
</tr>

<tr name="Godot-Asset">
<td>Godot Asset</td>
<td align="center"><code>.png</code>, <code>.ogg</code>, <code>.mp3</code>, <code>.csv</code>, <code>.txt</code></td>
<td><a href="#snake_case"><code>snake_case</code></a> describing the asset's content/purpose.</td>
<td>
<a href="https://github.com/OpenVicProject/OpenVic/blob/master/game/assets/graphics/loading_screen.png"><code>loading_screen.png</code></a>,
<a href="https://github.com/OpenVicProject/OpenVic/blob/master/game/assets/audio/sfx/click.ogg"><code>click.ogg</code></a>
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

<tr name="C++-Namespace">
<td>Namespace</td>
<td/>
<td><a href="#snake_case"><code>snake_case</code></a> describing the namespace's content. Prefer one word names.</td>
<td><code>namespace&nbsp;OpenVic::detail</code></td>
</tr>

<tr name="C++-Class">
<td>Class</td>
<td/>
<td><a href="#PascalCase"><code>PascalCase</code></a> describing the class' purpose.</td>
<td><code>class&nbsp;ArgumentParser</code></td>
</tr>

<tr name="C++-Struct">
<td>Struct</td>
<td/>
<td><a href="#PascalCase"><code>PascalCase</code></a> describing the struct's purpose.</td>
<td><code>struct&nbsp;TopBar</code></td>
</tr>

<tr name="C++-Enum-Name">
<td>Enum&nbsp;Name</td>
<td/>
<td><a href="#PascalCase"><code>PascalCase</code></a> describing the enum's purpose.</td>
<td><code>enum&nbsp;BudgetType</code></td>
</tr>

<tr name="C++-Enum-Value">
<td>Enum&nbsp;Value</td>
<td/>
<td><a href="#CAPITAL_SNAKE_CASE"><code>CAPITAL_SNAKE_CASE</code></a> describing the enum's value, prefixed with the enum's type.</td>
<td><code>enum&nbsp;BudgetType&nbsp;{&nbsp;BUDGET_TYPE_EXPENSES&nbsp;};</code></td>
</tr>

<tr name="C++-Function">
<td>Function/Method</td>
<td/>
<td><a href="#snake_case"><code>snake_case</code></a> describing the function's purpose.</td>
<td><code>Variant::Type&nbsp;get_type()&nbsp;const</code></td>
</tr>

<tr name="C++-Private-Function">
<td>Private&nbsp;Function/Method</td>
<td>Includes functions not bound for Godot.</td>
<td><a href="#snake_case"><code>snake_case</code></a> describing the function's purpose, prefixed with an underscore (<code>_</code>).</td>
<td><code>Variant&nbsp;_get_empty_value_for(Variant::Type&nbsp;p_type)</code></td>
</tr>

<tr name="C++-Macro">
<td>Macro</td>
<td/>
<td><a href="#CAPITAL_SNAKE_CASE"><code>CAPITAL_SNAKE_CASE</code></a> describing the macro's purpose, prefixed with <code>OV_</code>.</td>
<td><code>OV_BIND_METHOD</code></td>
</tr>

<tr name="C++-Constant">
<td>Constant</td>
<td/>
<td><a href="#snake_case"><code>snake_case</code></a> describing the constant's purpose.</td>
<td><code>String value_placeholder;</code></td>
</tr>

<tr name="C++-Variable">
<td>Variable</td>
<td/>
<td><a href="#snake_case"><code>snake_case</code></a> describing the variable's purpose.</td>
<td><code>float max_height;</code></td>
</tr>

<tr name="C++-Template-Typename">
<td>Template Typename</td>
<td/>
<td>Either <code>T</code> or <a href="#PascalCase"><code>PascalCase</code></a> describing the typename's purpose, suffixed with a <code>T</code></td>
<td><code>template&lt;typename&nbsp;ToT,&nbsp;typename&nbsp;FromT&gt;</code></td>
</tr>

<tr>
<th colspan="4"><h4>GDScript Concepts</h4></th>
</tr>

<tr>
<th/>
<th>Notes</th>
<th/>
<th/>
</tr>

<tr name="GDScript-Class-Name">
<td>Class Name</td>
<td/>
<td><a href="#PascalCase"><code>PascalCase</code></a> describing the <code>class_name</code>'s purpose.</td>
<td><code>class_name GameDebug</code></td>
</tr>

<tr name="GDScript-Class">
<td>Class</td>
<td/>
<td><a href="#PascalCase"><code>PascalCase</code></a> describing the class' purpose.</td>
<td><code>class BuildingSlot</code></td>
</tr>

<tr name="GDScript-Enum-Name">
<td>Enum&nbsp;Name</td>
<td/>
<td><a href="#PascalCase"><code>PascalCase</code></a> describing the enum's purpose.</td>
<td><code>enum&nbsp;BudgetType</code></td>
</tr>

<tr name="GDScript-Enum-Value">
<td>Enum&nbsp;Value</td>
<td/>
<td><a href="#CAPITAL_SNAKE_CASE"><code>CAPITAL_SNAKE_CASE</code></a> describing the enum's value.</td>
<td><code>enum&nbsp;Screen&nbsp;{&nbsp;PRODUCTION&nbsp;}</code></td>
</tr>

<tr name="GDScript-Function">
<td>Function/Method</td>
<td/>
<td><a href="#snake_case"><code>snake_case</code></a> describing the function's purpose.</td>
<td><code>func&nbsp;start_loading_screen(thread_safe_function)</code></td>
</tr>

<tr name="GDScript-Private-Function">
<td>Private&nbsp;Function/Method</td>
<td>These functions are not meant for general access.</td>
<td><a href="#snake_case"><code>snake_case</code></a> describing the function's purpose, prefixed with an underscore (<code>_</code>).</td>
<td><code>func&nbsp;_setup_compatibility_mode_paths()</code></td>
</tr>

<tr name="GDScript-Constant">
<td>Constant</td>
<td/>
<td><a href="#CAPITAL_SNAKE_CASE"><code>CAPITAL_SNAKE_CASE</code></a> describing the constant's purpose.</td>
<td><code>const PRODUCED_GOOD_COUNT</code></td>
</tr>

<tr name="GDScript-Private-Constant">
<td>Private Constant</td>
<td>These constants are not meant for general access, only applies to class constants.</td>
<td><a href="#CAPITAL_SNAKE_CASE"><code>CAPITAL_SNAKE_CASE</code></a> describing the constant's purpose, prefixed with an underscore (<code>_</code>).</td>
<td><code>const _INSTANCE_COUNT</code></td>
</tr>

<tr name="GDScript-Variable">
<td>Variable</td>
<td/>
<td><a href="#snake_case"><code>snake_case</code></a> describing the variable's purpose.</td>
<td><code>var source_path : String</code></td>
</tr>

<tr name="GDScript-Private-Variable">
<td>Private Variable</td>
<td>These variables are not meant for general access, only applies to member variables.</td>
<td><a href="#snake_case"><code>snake_case</code></a> describing the variable's purpose, prefixed with an underscore (<code>_</code>).</td>
<td><code>var _map_view : MapView</code></td>
</tr>

<tr>
<th colspan="4"><h4>GDShader Concepts</h4></th>
</tr>

<tr>
<th/>
<th>Notes</th>
<th/>
<th/>
</tr>

<tr name="GDShader-Struct">
<td>Struct</td>
<td/>
<td><a href="#PascalCase"><code>PascalCase</code></a> describing the struct's purpose.</td>
<td><code>struct CornerArgs</code></td>
</tr>

<tr name="GDShader-Function">
<td>Function</td>
<td/>
<td><a href="#snake_case"><code>snake_case</code></a> describing the function's purpose.</td>
<td><code>vec3 get_map_colour(vec2 uv)</code></td>
</tr>

<tr name="GDShader-Macro">
<td>Macro</td>
<td/>
<td><a href="#CAPITAL_SNAKE_CASE"><code>CAPITAL_SNAKE_CASE</code></a> describing the macro's purpose.</td>
<td><code>#define SAMPLE(N)</code></td>
</tr>

<tr name="GDShader-Constant">
<td>Constant</td>
<td/>
<td>Minimal <a href="#CAPITAL_SNAKE_CASE"><code>CAPITAL_SNAKE_CASE</code></a> describing the constant's purpose.</td>
<td><code>const uint BILLBOARD_COUNT</code></td>
</tr>

<tr name="GDShader-Variable">
<td>Variable</td>
<td/>
<td><a href="#snake_case"><code>snake_case</code></a> describing the variable's purpose.</td>
<td><code>uint scaled_index</code></td>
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

<tr name="camelCase">
<td><code>camelCase</code></td>
<td>First letter of each word is uppercase except for the first word with no underscore between the words.</td>
<td><code>helloWorld</code></td>
</tr>
</table>

## C++ Style Guide
> [!NOTE]
> This style guide refers to general style mandates which are not enforced by `clang-format v22.1.1`. If `clang-format` can be used to enforce the style instead, the mandate will be removed from here. Always run [`pre-commit`](https://pre-commit.com/) to validate style checks.

- <div name="remove-trailing-whitespace" />Always remove trailing whitespace.
- <div name="header-directive-at-top" />Prefer to keep header <code>#include</code> directives at the top of the file.
- <div name="OpenVic-namespace" />Always place code within an <code>OpenVic</code> namespace.
- <div name="using-namespace" />Never use <code>using namespace</code> in any file that'll be included somewhere, you may use <code>using namespace OpenVic;</code> and <code>using namespace godot;</code> inside cpp source files.
- <div name="avoid-auto" />Avoid the use of the <code>auto</code> keyword except where it is impossible to avoid. This ensures our codebase is readable without a dedicated IDE.
- <div name="prefer-inline-static-functions" />Prefer <code>inline static</code> member functions to lambdas, unless the function is a one liner like <code>[](int&nbsp;a,&nbsp;int&nbsp;b)&nbsp;&#8209;>&nbsp;bool&nbsp;{ return&nbsp;a&nbsp;>&nbsp;b; }</code> lambda functions can make reading code more difficult and tends to trip up <code>clang-format</code>.
- <div name="use-pragma-once" />Use <code>#pragma once</code> for C++ headers.
- <div name="do-not-use-rtti" />Do not use <a href="https://en.wikipedia.org/wiki/Run-time_type_information">Runtime Type Information</a> features, it is generally disabled in our codebases. It has negative performance and binary size impacts and trends towards bad habits.
- <div name="do-not-use-exceptions" />Do not use <a href="https://en.cppreference.com/w/cpp/language/exceptions.html">Exceptions</a>, <code>try</code>, or <code>catch</code>, they are disabled in our codebases. It has negative performance and binary size impacts. Prefer error codes, <a href="https://docs.godotengine.org/en/latest/engine_details/architecture/common_engine_methods_and_macros.html">Godot's error handling</a>, or OpenVic error handling.
- <div name="multiple-variables" />You may declare multiple variables at once. Do not declare multiple pointer variables at once.
- <div name="keep-initialize-with-declaration" />Where possible, keep initialization with the variable's declaration.
- <div name="keep-initialize-with-declaration" />Where possible, keep initialization with the variable's declaration.
- <div name="use-const" />Use <code>const</code> wherever a one-time assigned immutable variable is intended, including parameters. Avoid <code>const</code> as class members unless they are <code>static</code>.
- <div name="prefer-constexpr" />Prefer <code>constexpr</code> to <code>const</code> where possible.
- <div name="variable-type-specifier-order" />Order type related specifiers like so: <code>&lt;type&gt; const* const</code>, <code>&lt;type&gt; const&</code>, <code>&lt;type&gt;&</code>, <code>&lt;type&gt;&&</code>
- <div name="reference-parameter-preferences" />Prefer rvalue reference (<code>Type&&</code>) parameters to <code>Type const&</code> parameters and const reference (<code>Type const&</code>) parameters to reference (<code>Type&</code>) parameters.
- <div name="declarator-specifier-order" />Order specifiers like so:<br>
    <ol type="1">
    <li><code>extern</code></li>
    <li><code>inline</code></li>
    <li><code>static</code></li>
    <li><code>mutable</code></li>
    <li><code>constexpr</code></li>
    <li><code>const</code></li>
    <li><code>volatile</code></li>
    </ol>
- <div name="prefer-class" />Prefer <code>class</code> to <code>struct</code> declarations except when the type is small and contains only public variables, exceptions may exist for small helper member functions.
- <div name="access-specifier-order" />Prefer to order access specifiers with <code>private</code> first, <code>protected</code> second, and <code>public</code> last. Minimize the amount of access specifiers as much as possible by grouping members together.
- <div name="group-members" />Group members together by a common purpose, use, or category. Use a newline to seperate member groups. 
- <div name="prefer-const-functions" />Prefer marking member functions as <code>const</code> if they do not mutate the object instance.
- <div name="prefer-static-functions" />Prefer marking member functions as <code>static</code> if they do not relate to or access the object instance, exceptions may be made if it makes code easier to read.
- <div name="enum-vs-enum-class" />Prefer <code>enum class</code> to <code>enum</code> except for any enums bound to Godot.
- <div name="use-type-alias" />Always use <code>using</code> type alias declarations, never use <code>typedef</code> declarations.
- <div name="avoid-c-style-cast" />Avoid C-style casts (e.g. <code>(int)float_value</code>), always prefer <code>static_cast</code> first, <code>reinterpret_cast</code> second, and <code>const_cast</code> last. See <a href="#do-not-use-rtti">our guide on RTTI</a> for <code>dynamic_cast</code>.
- <div name="" />If <code>clang-format</code> separates the return type of the function from its name, use comments to split the parameters onto a newline. For example:<br><br>

    ```c++
    std::pair<LongTypeName, AnotherLongTypeName> a_long_long_long_long_long_function_name(LongTypeName a, LongTypeName b) const;
    ```
    May get formatted by `clang-format` as:
    ```c++
    std::pair<LongTypeName, AnotherLongTypeName>
    a_long_long_long_long_long_function_name(LongTypeName a, LongTypeName b) const;
    ```
    Prefer:
    ```c++
    std::pair<LongTypeName, AnotherLongTypeName> a_long_long_long_long_long_function_name( //
        LongTypeName a, LongTypeName b
    ) const;
    ```

## GDScript Style Guide
See the [GDScript Style Guide](https://docs.godotengine.org/en/stable/tutorials/scripting/gdscript/gdscript_styleguide.html) in the Godot Engine's Documentation.