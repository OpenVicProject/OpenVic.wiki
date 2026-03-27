> [!NOTE]
> Run `godot` with arguments in the project's `game` directory.

### Quick Commands
<table>
<tr>
<th width="500" align="left">Command</td>
<th width="2000" align="left">Description</td>
</tr>

<tr name="godot">
<td><code>godot</code></td>
<td>Runs OpenVic as if you pressed play in the Godot Editor, without having opened the Godot Editor.</td>
</tr>

<tr name="godot-e">
<td><code>godot -e</code></td>
<td>Opens the project in the Godot Editor.</td>
</tr>

<tr name="godot--">
<td><code>godot -- &lt;arguments&gt;</code></td>
<td>Runs OpenVic like <a href="#godot"><code>godot</code></a> by passing game arguments to <a href="https://docs.godotengine.org/en/stable/classes/class_os.html#class-os-method-get-cmdline-user-args"><code>OS.get_cmdline_user_args()</code></a>. See <a href="#Game-Arguments">Game Arguments</a>.</td>
</tr>

<tr name="godot-e">
<td><code>godot&nbsp;&#8209;&#8209;doctool&nbsp;../extension &#8209;&#8209;gdextension&#8209;docs&nbsp;&#8209;&#8209;headless</code></td>
<td>
Runs the GDExtension's documentation generator, using <code>extension/doc_classes</code> as the XML documentation directory.<br>
<code>&#8209;&#8209;headless</code> ensures the engine will not try to run the renderer.<br>
This is a required step whenever GDExtension bindings are changed.</td>
</tr>
</table>

### Game Arguments
> [!NOTE]
> To run specifically for the game instead of Godot as a whole, run the arguments with <code>godot &#8209;&#8209;</code>.

<table>
<tr>
<th width="350" align="left">Argument</td>
<th width="1600" align="left">Description</td>
</tr>

<tr name="game-debug">
<td><code>&#8209;&#8209;game&#8209;debug</code>, <code>&#8209;&#8209;debug&#8209;mode</code>, <code>&#8209;&#8209;debug</code>, <code>&#8209;d</code></td>
<td>Starts the game in debug mode.</td>
</tr>

<tr name="base-path">
<td><code>&#8209;&#8209;base&#8209;path&nbsp;[path]</code>, <code>&#8209;b&nbsp;[path]</code></td>
<td>Load Victoria 2 assets from a specific path.</td>
</tr>

<tr name="search-path">
<td><code>&#8209;&#8209;search&#8209;path&nbsp;[path]</code>, <code>&#8209;s&nbsp;[path]</code></td>
<td>Search for Victoria 2 assets at a specific path.</td>
</tr>

<tr name="mod">
<td><code>&#8209;&#8209;mod&nbsp;&lt;mods&gt;</code>, <code>&#8209;m&nbsp;&lt;mods&gt;</code></td>
<td>Load Victoria 2 mods.</td>
</tr>

<tr name="help">
<td><code>&#8209;&#8209;help</code>, <code>&#8209;h</code></td>
<td>Displays OpenVic help and quits.</td>
</tr>
</table>

### Godot Arguments
<table>
<tr>
<th width="350" align="left">Argument</td>
<th width="1600" align="left">Description</td>
</tr>

<tr name="language">
<td><code>&#8209;&#8209;language&nbsp;&lt;locale&gt;</code>, <code>&#8209;l&nbsp;&lt;locale&gt;</code></td>
<td>Use a specific locale (<code>&lt;locale&gt;</code> being a two-letter code).</td>
</tr>

<tr name="audio-driver">
<td><code>&#8209;&#8209;audio&#8209;driver&nbsp;&lt;driver&gt;</code></td>
<td>Audio driver. Use <a href="#godot-help"><code>&#8209;&#8209;help</code></a> first to display the list of available drivers.</td>
</tr>

<tr name="display-driver">
<td><code>&#8209;&#8209;display&#8209;driver&nbsp;&lt;driver&gt;</code></td>
<td>Display driver (and rendering driver). Use <a href="#godot-help"><code>&#8209;&#8209;help</code></a> first to display the list of available drivers.</td>
</tr>

<tr name="audio-output-latency">
<td><code>&#8209;&#8209;audio&#8209;output&#8209;latency&nbsp;&lt;ms&gt;</code></td>
<td>Override audio output latency in milliseconds (default is 15 ms).<br>
Lower values make sound playback more reactive but increase CPU usage, and may result in audio cracking if the CPU can't keep up.</td>
</tr>

<tr name="rendering-method">
<td><code>&#8209;&#8209;rendering&#8209;method&nbsp;&lt;renderer&gt;</code></td>
<td>Renderer name. Requires driver support.</td>
</tr>

<tr name="rendering-driver">
<td><code>&#8209;&#8209;rendering&#8209;driver&nbsp;&lt;driver&gt;</code></td>
<td>Rendering driver (depends on display driver). Use <a href="#godot-help"><code>&#8209;&#8209;help</code></a> first to display the list of available drivers.</td>
</tr>

<tr name="log-file">
<td><code>&#8209;&#8209;log&#8209;file&nbsp;&lt;file&gt;</code></td>
<td>Write output/error log to the specified path instead of the default location defined by the project.<br>
<code>&lt;file&gt;</code> path should be absolute or relative to the project directory.</td>
</tr>

<tr name="write-movie">
<td><code>&#8209;&#8209;write&#8209;movie&nbsp;&lt;file&gt;</code></td>
<td>Write a video to the specified path (usually with .avi or .png extension).<br>
<a href="#fixed-fps"><code>&#8209;&#8209;fixed&#8209;fps</code></a> is forced when enabled, but it can be used to change movie FPS.<br>
<a href="#disable-vsync"><code>&#8209;&#8209;disable&#8209;vsync</code></a> can speed up movie writing but makes interaction more difficult.<br>
<a href="https://docs.godotengine.org/en/stable/tutorials/editor/command_line_tutorial.html#command-line-reference"><code>&#8209;&#8209;quit-after</code></a> can be used to specify the number of frames to write.</td>
</tr>

<tr name="full-screen">
<td><code>&#8209;&#8209;full&#8209;screen</code>, <code>&#8209;f</code></td>
<td>Request fullscreen mode.</td>
</tr>

<tr name="maximized">
<td><code>&#8209;&#8209;maximized</code>, <code>&#8209;m</code></td>
<td>Request a maximized window.</td>
</tr>

<tr name="windowed">
<td><code>&#8209;&#8209;windowed</code>, <code>&#8209;w</code></td>
<td>Request windowed mode.</td>
</tr>

<tr name="always-on-top">
<td><code>&#8209;&#8209;always&#8209;on&#8209;top</code>, <code>&#8209;t</code></td>
<td>Request an always-on-top window.</td>
</tr>

<tr name="resolution">
<td><code>&#8209;&#8209;resolution&nbsp;&lt;W&gt;x&lt;H&gt;</code></td>
<td>Request window resolution.</td>
</tr>

<tr name="position">
<td><code>&#8209;&#8209;position&nbsp;&lt;X&gt;,&lt;Y&gt;</code></td>
<td>Request window position.</td>
</tr>

<tr name="screen">
<td><code>&#8209;&#8209;screen&nbsp;&lt;N&gt;</code></td>
<td>Request window screen.</td>
</tr>

<tr name="single-window">
<td><code>&#8209;&#8209;single&#8209;window</code></td>
<td>Use a single window (no separate subwindows).</td>
</tr>

<tr name="debug">
<td><code>&#8209;&#8209;debug</code>, <code>&#8209;d</code></td>
<td>Debug (local stdout debugger).</td>
</tr>

<tr name="breakpoints">
<td><code>&#8209;&#8209;breakpoints</code>, <code>&#8209;b</code></td>
<td>Breakpoint list as source::line comma-separated pairs, no spaces (use %%20 instead).</td>
</tr>
 
<tr name="ignore-error-breaks">
<td><code>&#8209;&#8209;ignore&#8209;error&#8209;breaks</code></td>
<td>If debugger is connected, prevents sending error breakpoints.</td>
</tr>

<tr name="profiling">
<td><code>&#8209;&#8209;profiling</code></td>
<td>Enable profiling in the script debugger.</td>
</tr>

<tr name="gpu-profile">
<td><code>&#8209;&#8209;gpu&#8209;profile</code></td>
<td>Show a GPU profile of the tasks that took the most time during frame rendering.</td>
</tr>

<tr name="gpu-validation">
<td><code>&#8209;&#8209;gpu&#8209;validation</code></td>
<td>Enable graphics API validation layers for debugging.</td>
</tr>

<tr name="generate-spirv-debug-info">
<td><code>&#8209;&#8209;generate&#8209;spirv&#8209;debug&#8209;info</code></td>
<td>Generate SPIR-V debug information (Vulkan only). This allows source-level shader debugging with RenderDoc.</td>
</tr>

<tr name="extra-gpu-memory-tracking">
<td><code>&#8209;&#8209;extra&#8209;gpu&#8209;memory&#8209;tracking</code></td>
<td>
Enables additional memory tracking (see class reference for <code>RenderingDevice.get_driver_and_device_memory_report()</code> and linked methods). Currently only implemented for Vulkan. Enabling this feature may cause crashes on some systems due to buggy drivers or bugs in the Vulkan Loader. See <a href="https://github.com/godotengine/godot/issues/95967">godotengine/godot#95967</a></td>
</tr>

<tr name="accurate-breadcrumbs">
<td><code>&#8209;&#8209;accurate&#8209;breadcrumbs</code></td>
<td>Force barriers between breadcrumbs. Useful for narrowing down a command causing GPU resets. Currently only implemented for Vulkan.</td>
</tr>

<tr name="remote-debug">
<td><code>&#8209;&#8209;remote&#8209;debug&nbsp;&lt;uri&gt;</code></td>
<td>Remote debug (<code>&lt;protocol&gt;://&lt;host/IP&gt;[:&lt;port&gt;]</code>, e.g. <code>tcp://127.0.0.1:6007</code>).</td>
</tr>

<tr name="max-fps">
<td><code>&#8209;&#8209;max&#8209;fps&nbsp;&lt;fps&gt;</code></td>
<td>Set a maximum number of frames per second rendered (can be used to limit power usage). A value of 0 results in unlimited framerate.</td>
</tr>

<tr name="frame-delay">
<td><code>&#8209;&#8209;frame&#8209;delay&nbsp;&lt;ms&gt;</code></td>
<td>Simulate high CPU load (delay each frame by <ms> milliseconds). Do not use as a FPS limiter; use &#8209;&#8209;max-fps instead.</td>
</tr>

<tr name="time-scale">
<td><code>&#8209;&#8209;time&#8209;scale&nbsp;&lt;scale&gt;</code></td>
<td>Force time scale (higher values are faster, 1.0 is normal speed).</td>
</tr>

<tr name="disable-vsync">
<td><code>&#8209;&#8209;disable&#8209;vsync</code></td>
<td>Forces disabling of vertical synchronization, even if enabled in the project settings. Does not override driver-level V-Sync enforcement.</td>
</tr>

<tr name="disable-crash-handler">
<td><code>&#8209;&#8209;disable&#8209;crash&#8209;handler</code></td>
<td>Disable crash handler when supported by the platform code.</td>
</tr>

<tr name="fixed-fps">
<td><code>&#8209;&#8209;fixed&#8209;fps&nbsp;&lt;fps&gt;</code></td>
<td>Force a fixed number of frames per second. This setting disables real-time synchronization.</td>
</tr>

<tr name="print-fps">
<td><code>&#8209;&#8209;print&#8209;fps</code></td>
<td>Print the frames per second to the stdout.</td>
</tr>

<tr name="godot-help">
<td><code>&#8209;&#8209;help</code>, <code>&#8209;h</code></td>
<td>Display this Godot Engine help message.</td>
</tr>

<tr name="godot-version">
<td><code>&#8209;&#8209;version</code></td>
<td>Display the Godot Engine version string.</td>
</tr>

<tr name="verbose">
<td><code>&#8209;&#8209;verbose</code>, <code>&#8209;v</code></td>
<td>Use verbose stdout mode.</td>
</tr>

<tr name="quiet">
<td><code>&#8209;&#8209;quiet</code></td>
<td>Quiet mode, silences stdout messages. Errors are still displayed.</td>
</tr>
</table>

> [!NOTE]
> For a full list of Godot arguments see [Godot's Command Line Reference](https://docs.godotengine.org/en/stable/tutorials/editor/command_line_tutorial.html#command-line-reference).