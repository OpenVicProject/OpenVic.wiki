### Build Options
<table>
<tr>
<th width="100" align="left">Option</td>
<th width="250">Values</td>
<th width="175">Platform</td>
<th width="1600" align="left">Description</td>
</tr>

<tr>
<td>

`dev_build`
</td>
<td>

`yes`, `no`
</td>
<td>
All
</td>
<td>

Whether to build debugger flags. e.g. Enables the use of breakpoints when a debugger active.
</td>
</tr>

<tr>
<td>

`debug_symbols`
</td>
<td>

`yes`, `no`
</td>
<td>
All
</td>
<td>

Whether to build debug symbols.
</td>
</tr>

<tr>
<td>

`platform`
</td>
<td>

`linux`, `macos`, `windows`
</td>
<td>
All
</td>
<td>
The target platform to build the GDExtension for.
</td>
</tr>

<tr>
<td>

`target`
</td>
<td>

`editor`, `template_release`, `template_debug`
</td>
<td>
All
</td>
<td>

The type of build the GDExtension is built for, `editor` is meant for running in the editor, templates are meant for exporting with release and debug respectively.
</td>
</tr>

<tr>
<td>

`arch`
</td>
<td>

`universal`, `x86_32`, `x86_64`, `arm32`, `arm64`, `rv64`, `ppc32`, `ppc64`, `wasm32`
</td>
<td>
All
</td>
<td>
The type of architecture to build for.
</td>
</tr>

<tr>
<td>

`lto`
</td>
<td>

`none`, `auto`, `thin`, `full`
</td>
<td>
All
</td>
<td>

Link-Time Optimization:
- `auto`:
    - If Linux or `use_llvm=yes` or `use_mingw=yes` on Windows then becomes `full`
    - Else if Mac then becomes `none`

- `none` - Disables Link-Time Optimization
- `thin` - Only available if `use_llvm=yes`, see [ThinLTO](https://clang.llvm.org/docs/ThinLTO.html)
- `full` - Full Link-Time Optimization
</td>
</tr>

<tr>
<td>

`optimize`
</td>
<td>

`auto`, `none`, `custom`, `debug`, `speed`, `speed_trace`, `size`
</td>
<td>
All
</td>
<td>

Optimization level:
- `auto`:
    - If `dev_build=yes` then becomes `none`
    - Else if `target` is `editor` or `template_debug` then becomes `speed_trace`
    - Else becomes `speed`

- `none` - Disables optimization, on MSVC builds with `/Od`, else builds with `-O0`
- `custom`
- `debug` - On MSVC builds with `/Od`, else builds with `-Od`
- `speed` - On MSVC builds with `/O2`and links with `/OPT:REF`, else builds with `-O3`
- `speed_trace` - On MSVC builds with `/O2`and links with `/OPT:REF` and `/OPT:NOICF`, else builds with `-O2`
- `size` - On MSVC builds with `/O1`and links with `/OPT:REF` and `/OPT:NOICF`, else builds with `-Os`
</td>
</tr>

<tr>
<td>

`harden_memory`
</td>
<td>

`auto`, `none`, `fast`
</td>
<td>
All
</td>
<td>

The level of memory hardening that should be used:
- `auto`:
    - If `dev_build=yes` then becomes `full`
    - Else becomes `none`

- `none` - Disables memory hardening
- `fast` - Enables a set of performant options for memory hardening, e.g. out-of-bounds memory access will crash for standard library classes
</td>
</tr>

<tr>
<td>

`compiledb`
</td>
<td>

`yes`, `no`
</td>
<td>
All
</td>
<td>

Whether to generate compilation DB (`compile_commands.json`) for external tools.
</td>
</tr>

<tr>
<td>

`compiledb_file`
</td>
<td></td>
<td>
All
</td>
<td>

Path to a custom `compile_commands.json` file.
</td>
</tr>

<tr>
<td>

`use_hot_reload`
</td>
<td>

`yes`, `no`
</td>
<td>
All
</td>
<td>

Whether the build accounts for potential hot reloading of the GDExtension while Godot is running, only applicable for the `editor` target.
</td>
</tr>

<tr>
<td>

`use_ubsan`
</td>
<td>

`yes`, `no`
</td>
<td>
Linux, Mac
</td>
<td>
Whether the project is built with Undefined Behavior Sanitizer.
</td>
</tr>

<tr>
<td>

`use_asan`
</td>
<td>

`yes`, `no`
</td>
<td>
All
</td>
<td>
Whether the project is built with Address Sanitizer.
</td>
</tr>

<tr>
<td>

`use_tsan`
</td>
<td>

`yes`, `no`
</td>
<td>
Linux, Mac
</td>
<td>
Whether the project is built with Thread Sanitizer.
</td>
</tr>

<tr>
<td>

`use_msan`
</td>
<td>

`yes`, `no`
</td>
<td>
Linux
</td>
<td>
Whether the project is built with Memory Sanitizer.
</td>
</tr>

<tr>
<td>

`use_lsan`
</td>
<td>

`yes`, `no`
</td>
<td>
Linux
</td>
<td>
Whether the project is built with Leak Sanitizer.
</td>
</tr>

<tr>
<td>

`use_llvm`
</td>
<td>

`yes`, `no`
</td>
<td>
Linux, Windows
</td>
<td>
Whether the project is built using LLVM or not.
</td>
</tr>

<tr>
<td>

`use_static_cpp`
</td>
<td>

`yes`, `no`
</td>
<td>
Linux, Windows
</td>
<td>
Whether the project is built linking the C++ standard library statically.
</td>
</tr>

<tr>
<td>

`verbose`
</td>
<td>

`yes`, `no`
</td>
<td>
All
</td>
<td>
Whether the project is built with verbose build output.
</td>
</tr>
</table>