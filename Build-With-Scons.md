### Quick Commands

> [!NOTE]
> Run commands in the project's root directory.

<table>
<tr>
<th width="500" align="left">Command</td>
<th width="2000" align="left">Description</td>
</tr>

<tr name="scons">
<td><code>scons</code></td>
<td>Builds the project as an <a href="#target"><code>editor</code></a> target for the native platform with as many threads as cores minus 1, e.g. If you have 12 cores, it builds with 11 threads.</td>
</tr>

<tr name="scons-compiledb=yes-compiledb">
<td><code>scons compiledb=yes compiledb</code></td>
<td>Builds the project's compilation database without building the whole project, recommended to run if you added, removed, or moved any source files, see <a href="#compiledb"><code>compiledb</code></a>.</td>
</tr>

<tr name="scons-compiledb=yes">
<td><code>scons compiledb=yes</code></td>
<td>Builds the project's compilation database alongside building the whole project as an <a href="#target"><code>editor</code></a> target for the native platform, see <a href="#compiledb"><code>compiledb</code></a>.</td>
</tr>

<tr name="scons-dev_build=yes">
<td><code>scons dev_build=yes</code></td>
<td>Builds the project as an <a href="#target"><code>editor</code></a> target for the native platform with debugger support, see <a href="#dev_build"><code>dev_build</code></a>.</td>
</tr>

<tr name="scons--c">
<td><code>scons -c</code></td>
<td>Cleans/Deletes the project's build files.</td>
</tr>

<tr name="scons-target=template_release">
<td><code>scons target=template_release</code></td>
<td>Builds the project as a <a href="#target"><code>template_release</code></a> target, ready for release export in Godot. This does not build for running in the Godot Editor.</td>
</tr>

<tr name="scons-target=template_debug">
<td><code>scons target=template_debug</code></td>
<td>Builds the project as a <a href="#target"><code>template_debug</code></a> target, ready for debug export in Godot. This does not build for running in the Godot Editor.</td>
</tr>

<tr name="scons--help">
<td><code>scons --help</code></td>
<td>Lists out all build options, may include options inaccessible at root found in submodules.</td>
</tr>
</table>

### Build Options
<table>
<tr>
<th width="100" align="left">Option</td>
<th width="250">Values</td>
<th width="185">Platform</td>
<th width="1600" align="left">Description</td>
</tr>

<tr name="dev_build">
<td><code>dev_build</code></td>
<td><code>yes</code>, <code>no</code> (default)</td>
<td align="center">All</td>
<td>Whether to build debugger flags. e.g. Enables the use of breakpoints when a debugger is active.</td>
</tr>

<tr name="debug_symbols">
<td><code>debug_symbols</code></td>
<td><code>yes</code>, <code>no</code> (default)</td>
<td align="center">All</td>
<td>Whether to build debug symbols.</td>
</tr>

<tr name="platform">
<td><code>platform</code></td>
<td><code>linux</code>, <code>macos</code>, <code>windows</code></td>
<td align="center">All</td>
<td>The target platform to build the GDExtension for. Default value is the detected native platform.</td>
</tr>

<tr name="target">
<td><code>target</code></td>
<td><code>editor</code> (default), <code>template_release</code>, <code>template_debug</code></td>
<td align="center">All</td>
<td>
The type of build the GDExtension is built for, <code>editor</code> is needed to run the project from the Godot Editor meaning any case that you have not exported the game, see <a href="Run-With-Godot">Run With Godot</a>. Template <code>target</code>s are meant only for exporting with release and debug Godot templates respectively. 
</td>
</tr>

<tr name="arch">
<td><code>arch</code></td>
<td>
<code>universal</code>, <code>x86_32</code>, <code>x86_64</code>,
<code>arm32</code>, <code>arm64</code>, <code>rv64</code>,
<code>ppc32</code>, <code>ppc64</code>, <code>wasm32</code>
</td>
<td align="center">All</td>
<td>The type of architecture to build for. Default value depends on <a href="#platform"><code>platform</code></a> and native architecture.</td>
</tr>

<tr name="lto">
<td><code>lto</code></td>
<td><code>auto</code> (default), <code>none</code>, <code>thin</code>, <code>full</code></td>
<td align="center">All</td>
<td>

Link-Time Optimization:
- `auto`:
    - If Linux or [`use_llvm=yes`](#use_llvm) or `use_mingw=yes` on Windows then becomes `full`
    - Else becomes `none`

- `none` - Disables Link-Time Optimization
- `thin` - Only available if [`use_llvm=yes`](#use_llvm), see [ThinLTO](https://clang.llvm.org/docs/ThinLTO.html)
- `full` - Full Link-Time Optimization
</td>
</tr>

<tr name="optimize">
<td><code>optimize</code></td>
<td>
<code>auto</code> (default), <code>none</code>, <code>custom</code>,
<code>debug</code>, <code>speed</code>, <code>speed_trace</code>,
<code>size</code>
</td>
<td align="center">All</td>
<td>

Optimization level:
- `auto`:
    - If [`dev_build=yes`](#dev_build) then becomes `none`
    - Else if [`target`](#target) is [`editor`](#target) or [`template_debug`](#target) then becomes `speed_trace`
    - Else becomes `speed`

- `none` - Disables optimization, on MSVC builds with `/Od`, else builds with `-O0`
- `custom`
- `debug` - On MSVC builds with `/Od`, else builds with `-Od`
- `speed` - On MSVC builds with `/O2` and links with `/OPT:REF`, else builds with `-O3`
- `speed_trace` - On MSVC builds with `/O2` and links with `/OPT:REF` and `/OPT:NOICF`, else builds with `-O2`
- `size` - On MSVC builds with `/O1` and links with `/OPT:REF` and `/OPT:NOICF`, else builds with `-Os`
</td>
</tr>

<tr name="harden_memory">
<td><code>harden_memory</code></td>
<td><code>auto</code> (default), <code>none</code>, <code>fast</code></td>
<td align="center">All</td>
<td>

The level of memory hardening that should be used:
- `auto`:
    - If [`dev_build=yes`](#dev_build) then becomes `fast`
    - Else becomes `none`

- `none` - Disables memory hardening
- `fast` - Enables a set of performant options for memory hardening, e.g. out-of-bounds memory access will crash for standard library classes
</td>
</tr>

<tr name="compiledb">
<td><code>compiledb</code></td>
<td><code>yes</code>, <code>no</code> (default)</td>
<td align="center">All</td>
<td>
Whether to generate compilation DB (<code>compile_commands.json</code>) for external tools. See <a href="https://clangd.llvm.org/design/compile-commands">clangd's Compile Commands</a> and <a href="https://clang.llvm.org/docs/JSONCompilationDatabase.html">Clang's JSON Compilation Database Format Specification</a> for details.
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
Whether the build accounts for potential hot reloading of the GDExtension while Godot is running. Defaults to <code>no</code> if <a href="#target"><code>target</code></a> is <a href="#target"><code>template_release</code></a>, else defaults to <code>yes</code>.
</td>
</tr>

<tr name="use_ubsan">
<td><code>use_ubsan</code></td>
<td><code>yes</code>, <code>no</code> (default)</td>
<td align="center">Linux, Mac</td>
<td>Whether the project is built with Undefined Behavior Sanitizer.</td>
</tr>

<tr name="use_asan">
<td><code>use_asan</code></td>
<td><code>yes</code>, <code>no</code> (default)</td>
<td align="center">All</td>
<td>Whether the project is built with Address Sanitizer.</td>
</tr>

<tr name="use_tsan">
<td><code>use_tsan</code></td>
<td><code>yes</code>, <code>no</code> (default)</td>
<td align="center">Linux, Mac</td>
<td>Whether the project is built with Thread Sanitizer.</td>
</tr>

<tr name="use_msan">
<td><code>use_msan</code></td>
<td><code>yes</code>, <code>no</code> (default)</td>
<td align="center">Linux</td>
<td>Whether the project is built with Memory Sanitizer.</td>
</tr>

<tr name="use_lsan">
<td><code>use_lsan</code></td>
<td><code>yes</code>, <code>no</code> (default)</td>
<td align="center">Linux</td>
<td>Whether the project is built with Leak Sanitizer.</td>
</tr>

<tr name="use_llvm">
<td><code>use_llvm</code></td>
<td><code>yes</code>, <code>no</code> (default)</td>
<td align="center">Linux, Windows</td>
<td>Whether the project is built using LLVM or not.</td>
</tr>

<tr name="use_static_cpp">
<td><code>use_static_cpp</code></td>
<td><code>yes</code>, <code>no</code> (default)</td>
<td align="center">Linux, Windows</td>
<td>Whether the project is built linking the C++ standard library statically.</td>
</tr>

<tr name="verbose">
<td><code>verbose</code></td>
<td><code>yes</code>, <code>no</code> (default)</td>
<td align="center">All</td>
<td>Whether the project is built with verbose build output.</td>
</tr>
</table>