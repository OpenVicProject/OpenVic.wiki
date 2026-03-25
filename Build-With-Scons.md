### Quick Commands
<table>
<tr>
<th width="500">Command</td>
<th width="2000" align="left">Description</td>
</tr>

<tr>
<td><code>scons </code></td>
<td></td>
</tr>
</table>

### Build Options
<table>
<tr>
<th width="100" align="left">Option</td>
<th width="250">Values</td>
<th width="175">Platform</td>
<th width="1600" align="left">Description</td>
</tr>

<tr name="dev_build">
<td><code>dev_build</code></td>
<td><code>yes</code>, <code>no</code></td>
<td align="center">All</td>
<td>Whether to build debugger flags. e.g. Enables the use of breakpoints when a debugger active.</td>
</tr>

<tr name="debug_symbols">
<td><code>debug_symbols</code></td>
<td><code>yes</code>, <code>no</code></td>
<td align="center">All</td>
<td>Whether to build debug symbols.</td>
</tr>

<tr name="platform">
<td><code>platform</code></td>
<td><code>linux</code>, <code>macos</code>, <code>windows</code></td>
<td align="center">All</td>
<td>The target platform to build the GDExtension for.</td>
</tr>

<tr name="target">
<td><code>target</code></td>
<td><code>editor</code>, <code>template_release</code>, <code>template_debug</code></td>
<td align="center">All</td>
<td>
The type of build the GDExtension is built for, <code>editor</code> is meant for running in the editor, templates are meant for exporting with release and debug respectively.
</td>
</tr>

<tr name="arch">
<td><code>arch</code></td>
<td>

`universal`, `x86_32`, `x86_64`, `arm32`, `arm64`, `rv64`, `ppc32`, `ppc64`, `wasm32`
</td>
<td align="center">All</td>
<td>The type of architecture to build for.</td>
</tr>

<tr name="lto">
<td><code>lto</code></td>
<td><code>none</code>, <code>auto</code>, <code>thin</code>, <code>full</code></td>
<td align="center">All</td>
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

<tr name="optimize">
<td><code>optimize</code></td>
<td>

`auto`, `none`, `custom`, `debug`, `speed`, `speed_trace`, `size`
</td>
<td align="center">All</td>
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

<tr name="harden_memory">
<td><code>harden_memory</code></td>
<td><code>auto</code>, <code>none</code>, <code>fast</code></td>
<td align="center">All</td>
<td>

The level of memory hardening that should be used:
- `auto`:
    - If `dev_build=yes` then becomes `full`
    - Else becomes `none`

- `none` - Disables memory hardening
- `fast` - Enables a set of performant options for memory hardening, e.g. out-of-bounds memory access will crash for standard library classes
</td>
</tr>

<tr name="compiledb">
<td><code>compiledb</code></td>
<td><code>yes</code>, <code>no</code></td>
<td align="center">All</td>
<td>
Whether to generate compilation DB (<code>compile_commands.json</code>) for external tools.
</td>
</tr>

<tr name="compiledb_file">
<td><code>compiledb_file</code></td>
<td></td>
<td align="center">All</td>
<td>Path to a custom <code>compile_commands.json</code> file.</td>
</tr>

<tr name="use_hot_reload">
<td><code>use_hot_reload</code></td>
<td><code>yes</code>, <code>no</code></td>
<td align="center">All</td>
<td>
Whether the build accounts for potential hot reloading of the GDExtension while Godot is running, only applicable for the <code>editor</code> target.
</td>
</tr>

<tr name="use_ubsan">
<td><code>use_ubsan</code></td>
<td><code>yes</code>, <code>no</code></td>
<td align="center">Linux, Mac</td>
<td>Whether the project is built with Undefined Behavior Sanitizer.</td>
</tr>

<tr name="use_asan">
<td><code>use_asan</code></td>
<td><code>yes</code>, <code>no</code></td>
<td align="center">All</td>
<td>Whether the project is built with Address Sanitizer.</td>
</tr>

<tr name="use_tsan">
<td><code>use_tsan</code></td>
<td><code>yes</code>, <code>no</code></td>
<td align="center">Linux, Mac</td>
<td>Whether the project is built with Thread Sanitizer.</td>
</tr>

<tr name="use_msan">
<td><code>use_msan</code></td>
<td><code>yes</code>, <code>no</code></td>
<td align="center">Linux</td>
<td>Whether the project is built with Memory Sanitizer.</td>
</tr>

<tr name="use_lsan">
<td><code>use_lsan</code></td>
<td><code>yes</code>, <code>no</code></td>
<td align="center">Linux</td>
<td>Whether the project is built with Leak Sanitizer.</td>
</tr>

<tr name="use_llvm">
<td><code>use_llvm</code></td>
<td><code>yes</code>, <code>no</code></td>
<td align="center">Linux, Windows</td>
<td>Whether the project is built using LLVM or not.</td>
</tr>

<tr name="use_static_cpp">
<td><code>use_static_cpp</code></td>
<td><code>yes</code>, <code>no</code></td>
<td align="center">Linux, Windows</td>
<td>Whether the project is built linking the C++ standard library statically.</td>
</tr>

<tr name="verbose">
<td><code>verbose</code></td>
<td><code>yes</code>, <code>no</code></td>
<td align="center">All</td>
<td>Whether the project is built with verbose build output.</td>
</tr>
</table>