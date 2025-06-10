<html>
<body>
<!--StartFragment--><h1 class="text-2xl font-bold mt-1 text-text-100" level="1">LobbyItems Plugin Wiki</h1>
<p class="whitespace-normal break-words">Welcome to the <strong>LobbyItems</strong> plugin wiki! This plugin provides customizable lobby cosmetics for Minecraft servers, including grappling hooks, double jump, and elytra boost functionality.</p>
<h2 class="text-xl font-bold text-text-100 mt-1 -mb-0.5" level="2">Table of Contents</h2>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0"><a class="underline" href="#installation">Installation</a></li>
<li class="whitespace-normal break-words" index="1"><a class="underline" href="#configuration">Configuration</a></li>
<li class="whitespace-normal break-words" index="2"><a class="underline" href="#commands--permissions">Commands &amp; Permissions</a></li>
<li class="whitespace-normal break-words" index="3"><a class="underline" href="#features">Features</a></li>
<li class="whitespace-normal break-words" index="4"><a class="underline" href="#api-documentation">API Documentation</a></li>
<li class="whitespace-normal break-words" index="5"><a class="underline" href="#troubleshooting">Troubleshooting</a></li>
</ul>
<hr>
<h2 class="text-xl font-bold text-text-100 mt-1 -mb-0.5" level="2">Installation</h2>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5" level="3">Requirements</h3>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0"><strong>Minecraft Version</strong>: 1.16+ (Paper/Spigot)</li>
<li class="whitespace-normal break-words" index="1"><strong>Java Version</strong>: 8+</li>
</ul>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5" level="3">Setup</h3>
<ol class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-decimal space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0">Download the latest release from the <a class="underline" href="../../releases">Releases</a> page</li>
<li class="whitespace-normal break-words" index="1">Place the <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">.jar</code> file in your server's <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">plugins</code> folder</li>
<li class="whitespace-normal break-words" index="2">Restart your server</li>
<li class="whitespace-normal break-words" index="3">Configure the plugin in <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">plugins/LobbyItems/config.yml</code></li>
<li class="whitespace-normal break-words" index="4">Reload the plugin or restart the server</li>
</ol>
<hr>
<h2 class="text-xl font-bold text-text-100 mt-1 -mb-0.5" level="2">Configuration</h2>
<p class="whitespace-normal break-words">The plugin is fully configurable through the <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">config.yml</code> file. Below are the main configuration sections:</p>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5" level="3">Cosmetic Box Settings</h3>
<pre><div class="relative group/copy rounded-lg"><div class="sticky opacity-0 group-hover/copy:opacity-100 top-2 py-2 h-12 w-0 float-right"><div class="absolute right-0 h-8 px-2 items-center inline-flex"><button class="inline-flex
  items-center
  justify-center
  relative
  shrink-0
  can-focus
  select-none
  disabled:pointer-events-none
  disabled:opacity-50
  disabled:shadow-none
  disabled:drop-shadow-none text-text-300
          border-transparent
          transition
          font-styrene
          duration-300
          ease-[cubic-bezier(0.165,0.85,0.45,1)]
          hover:bg-bg-400
          aria-pressed:bg-bg-400
          aria-checked:bg-bg-400
          aria-expanded:bg-bg-300
          hover:text-text-100
          aria-pressed:text-text-100
          aria-checked:text-text-100
          aria-expanded:text-text-100 h-8 w-8 rounded-md active:scale-95 backdrop-blur-md" type="button" aria-label="In die Zwischenablage kopieren" data-state="closed"><div class="relative"><svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" fill="currentColor" viewBox="0 0 256 256" class="transition-all opacity-100 scale-100"><path d="M200,32H163.74a47.92,47.92,0,0,0-71.48,0H56A16,16,0,0,0,40,48V216a16,16,0,0,0,16,16H200a16,16,0,0,0,16-16V48A16,16,0,0,0,200,32Zm-72,0a32,32,0,0,1,32,32H96A32,32,0,0,1,128,32Zm72,184H56V48H82.75A47.93,47.93,0,0,0,80,64v8a8,8,0,0,0,8,8h80a8,8,0,0,0,8-8V64a47.93,47.93,0,0,0-2.75-16H200Z"></path></svg><svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" fill="currentColor" viewBox="0 0 256 256" class="absolute top-0 left-0 transition-all opacity-0 scale-50"><path d="M229.66,77.66l-128,128a8,8,0,0,1-11.32,0l-56-56a8,8,0,0,1,11.32-11.32L96,188.69,218.34,66.34a8,8,0,0,1,11.32,11.32Z"></path></svg></div></button></div></div><div class="text-text-500 text-xs p-3.5 pb-0">yaml</div><div class=""><pre class="code-block__code !my-0 !rounded-lg !text-sm !leading-relaxed" style="background: transparent; color: rgb(171, 178, 191); text-shadow: rgba(0, 0, 0, 0.3) 0px 1px; font-family: &quot;Fira Code&quot;, &quot;Fira Mono&quot;, Menlo, Consolas, &quot;DejaVu Sans Mono&quot;, monospace; direction: ltr; text-align: left; white-space: pre; word-spacing: normal; word-break: normal; line-height: 1.5; tab-size: 2; hyphens: none; padding: 1em; margin: 0.5em 0px; overflow: auto; border-radius: 0.3em;"><code class="language-yaml" style="background: transparent; color: rgb(171, 178, 191); text-shadow: rgba(0, 0, 0, 0.3) 0px 1px; font-family: &quot;Fira Code&quot;, &quot;Fira Mono&quot;, Menlo, Consolas, &quot;DejaVu Sans Mono&quot;, monospace; direction: ltr; text-align: left; white-space: pre; word-spacing: normal; word-break: normal; line-height: 1.5; tab-size: 2; hyphens: none;"><span><span class="token key" style="color: rgb(209, 154, 102);">cosmetic-box</span><span class="token" style="color: rgb(171, 178, 191);">:</span><span>
</span></span><span><span>  </span><span class="token key" style="color: rgb(209, 154, 102);">permission</span><span class="token" style="color: rgb(171, 178, 191);">:</span><span> </span><span class="token" style="color: rgb(152, 195, 121);">"lobbyitems.cosmeticbox"</span><span>
</span></span><span><span>  </span><span class="token key" style="color: rgb(209, 154, 102);">material</span><span class="token" style="color: rgb(171, 178, 191);">:</span><span> </span><span class="token" style="color: rgb(152, 195, 121);">"ENDER_CHEST"</span><span>
</span></span><span><span>  </span><span class="token key" style="color: rgb(209, 154, 102);">display-name</span><span class="token" style="color: rgb(171, 178, 191);">:</span><span> </span><span class="token" style="color: rgb(152, 195, 121);">"&amp;6&amp;lCosmetic Box"</span><span>
</span></span><span><span>  </span><span class="token key" style="color: rgb(209, 154, 102);">lore</span><span class="token" style="color: rgb(171, 178, 191);">:</span><span>
</span></span><span><span>    </span><span class="token" style="color: rgb(171, 178, 191);">-</span><span> </span><span class="token" style="color: rgb(152, 195, 121);">"&amp;7Right-click to open"</span><span>
</span></span><span><span>    </span><span class="token" style="color: rgb(171, 178, 191);">-</span><span> </span><span class="token" style="color: rgb(152, 195, 121);">"&amp;6Choose your lobby items!"</span><span>
</span></span><span><span>  </span><span class="token key" style="color: rgb(209, 154, 102);">use-in-worlds</span><span class="token" style="color: rgb(171, 178, 191);">:</span><span>
</span></span><span><span>    </span><span class="token" style="color: rgb(171, 178, 191);">-</span><span> </span><span class="token" style="color: rgb(152, 195, 121);">"world"</span><span>
</span></span><span><span>  </span><span class="token key" style="color: rgb(209, 154, 102);">give-on-join</span><span class="token" style="color: rgb(171, 178, 191);">:</span><span>
</span></span><span><span>    </span><span class="token key" style="color: rgb(209, 154, 102);">enabled</span><span class="token" style="color: rgb(171, 178, 191);">:</span><span> </span><span class="token" style="color: rgb(224, 108, 117);">true</span><span>
</span></span><span><span>    </span><span class="token key" style="color: rgb(209, 154, 102);">worlds</span><span class="token" style="color: rgb(171, 178, 191);">:</span><span>
</span></span><span><span>      </span><span class="token" style="color: rgb(171, 178, 191);">-</span><span> </span><span class="token" style="color: rgb(152, 195, 121);">"world"</span><span>
</span></span><span><span>    </span><span class="token key" style="color: rgb(209, 154, 102);">slot</span><span class="token" style="color: rgb(171, 178, 191);">:</span><span> </span><span class="token" style="color: rgb(209, 154, 102);">8</span><span>
</span></span><span><span>    </span><span class="token key" style="color: rgb(209, 154, 102);">send-message</span><span class="token" style="color: rgb(171, 178, 191);">:</span><span> </span><span class="token" style="color: rgb(224, 108, 117);">true</span></span></code></pre></div></div></pre>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5" level="3">GUI Configuration</h3>
<pre><div class="relative group/copy rounded-lg"><div class="sticky opacity-0 group-hover/copy:opacity-100 top-2 py-2 h-12 w-0 float-right"><div class="absolute right-0 h-8 px-2 items-center inline-flex"><button class="inline-flex
  items-center
  justify-center
  relative
  shrink-0
  can-focus
  select-none
  disabled:pointer-events-none
  disabled:opacity-50
  disabled:shadow-none
  disabled:drop-shadow-none text-text-300
          border-transparent
          transition
          font-styrene
          duration-300
          ease-[cubic-bezier(0.165,0.85,0.45,1)]
          hover:bg-bg-400
          aria-pressed:bg-bg-400
          aria-checked:bg-bg-400
          aria-expanded:bg-bg-300
          hover:text-text-100
          aria-pressed:text-text-100
          aria-checked:text-text-100
          aria-expanded:text-text-100 h-8 w-8 rounded-md active:scale-95 backdrop-blur-md" type="button" aria-label="In die Zwischenablage kopieren" data-state="closed"><div class="relative"><svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" fill="currentColor" viewBox="0 0 256 256" class="transition-all opacity-100 scale-100"><path d="M200,32H163.74a47.92,47.92,0,0,0-71.48,0H56A16,16,0,0,0,40,48V216a16,16,0,0,0,16,16H200a16,16,0,0,0,16-16V48A16,16,0,0,0,200,32Zm-72,0a32,32,0,0,1,32,32H96A32,32,0,0,1,128,32Zm72,184H56V48H82.75A47.93,47.93,0,0,0,80,64v8a8,8,0,0,0,8,8h80a8,8,0,0,0,8-8V64a47.93,47.93,0,0,0-2.75-16H200Z"></path></svg><svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" fill="currentColor" viewBox="0 0 256 256" class="absolute top-0 left-0 transition-all opacity-0 scale-50"><path d="M229.66,77.66l-128,128a8,8,0,0,1-11.32,0l-56-56a8,8,0,0,1,11.32-11.32L96,188.69,218.34,66.34a8,8,0,0,1,11.32,11.32Z"></path></svg></div></button></div></div><div class="text-text-500 text-xs p-3.5 pb-0">yaml</div><div class=""><pre class="code-block__code !my-0 !rounded-lg !text-sm !leading-relaxed" style="background: transparent; color: rgb(171, 178, 191); text-shadow: rgba(0, 0, 0, 0.3) 0px 1px; font-family: &quot;Fira Code&quot;, &quot;Fira Mono&quot;, Menlo, Consolas, &quot;DejaVu Sans Mono&quot;, monospace; direction: ltr; text-align: left; white-space: pre; word-spacing: normal; word-break: normal; line-height: 1.5; tab-size: 2; hyphens: none; padding: 1em; margin: 0.5em 0px; overflow: auto; border-radius: 0.3em;"><code class="language-yaml" style="background: transparent; color: rgb(171, 178, 191); text-shadow: rgba(0, 0, 0, 0.3) 0px 1px; font-family: &quot;Fira Code&quot;, &quot;Fira Mono&quot;, Menlo, Consolas, &quot;DejaVu Sans Mono&quot;, monospace; direction: ltr; text-align: left; white-space: pre; word-spacing: normal; word-break: normal; line-height: 1.5; tab-size: 2; hyphens: none;"><span><span class="token key" style="color: rgb(209, 154, 102);">gui</span><span class="token" style="color: rgb(171, 178, 191);">:</span><span>
</span></span><span><span>  </span><span class="token key" style="color: rgb(209, 154, 102);">title</span><span class="token" style="color: rgb(171, 178, 191);">:</span><span> </span><span class="token" style="color: rgb(152, 195, 121);">"&amp;9&amp;lLobby Items"</span><span>
</span></span><span><span>  </span><span class="token key" style="color: rgb(209, 154, 102);">size</span><span class="token" style="color: rgb(171, 178, 191);">:</span><span> </span><span class="token" style="color: rgb(209, 154, 102);">27</span><span>
</span></span><span><span>  </span><span class="token key" style="color: rgb(209, 154, 102);">filler</span><span class="token" style="color: rgb(171, 178, 191);">:</span><span>
</span></span><span><span>    </span><span class="token key" style="color: rgb(209, 154, 102);">row-0</span><span class="token" style="color: rgb(171, 178, 191);">:</span><span>
</span></span><span><span>      </span><span class="token key" style="color: rgb(209, 154, 102);">material</span><span class="token" style="color: rgb(171, 178, 191);">:</span><span> </span><span class="token" style="color: rgb(152, 195, 121);">"LIGHT_BLUE_STAINED_GLASS_PANE"</span><span>
</span></span><span><span>    </span><span class="token key" style="color: rgb(209, 154, 102);">row-1</span><span class="token" style="color: rgb(171, 178, 191);">:</span><span>
</span></span><span><span>      </span><span class="token key" style="color: rgb(209, 154, 102);">material</span><span class="token" style="color: rgb(171, 178, 191);">:</span><span> </span><span class="token" style="color: rgb(152, 195, 121);">"CYAN_STAINED_GLASS_PANE"</span><span>
</span></span><span><span>    </span><span class="token key" style="color: rgb(209, 154, 102);">row-2</span><span class="token" style="color: rgb(171, 178, 191);">:</span><span>
</span></span><span><span>      </span><span class="token key" style="color: rgb(209, 154, 102);">material</span><span class="token" style="color: rgb(171, 178, 191);">:</span><span> </span><span class="token" style="color: rgb(152, 195, 121);">"BLUE_STAINED_GLASS_PANE"</span></span></code></pre></div></div></pre>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5" level="3">Cosmetic Items</h3>
<h4 class="text-base font-bold text-text-100 mt-1" level="4">Grappling Hook</h4>
<pre><div class="relative group/copy rounded-lg"><div class="sticky opacity-0 group-hover/copy:opacity-100 top-2 py-2 h-12 w-0 float-right"><div class="absolute right-0 h-8 px-2 items-center inline-flex"><button class="inline-flex
  items-center
  justify-center
  relative
  shrink-0
  can-focus
  select-none
  disabled:pointer-events-none
  disabled:opacity-50
  disabled:shadow-none
  disabled:drop-shadow-none text-text-300
          border-transparent
          transition
          font-styrene
          duration-300
          ease-[cubic-bezier(0.165,0.85,0.45,1)]
          hover:bg-bg-400
          aria-pressed:bg-bg-400
          aria-checked:bg-bg-400
          aria-expanded:bg-bg-300
          hover:text-text-100
          aria-pressed:text-text-100
          aria-checked:text-text-100
          aria-expanded:text-text-100 h-8 w-8 rounded-md active:scale-95 backdrop-blur-md" type="button" aria-label="In die Zwischenablage kopieren" data-state="closed"><div class="relative"><svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" fill="currentColor" viewBox="0 0 256 256" class="transition-all opacity-100 scale-100"><path d="M200,32H163.74a47.92,47.92,0,0,0-71.48,0H56A16,16,0,0,0,40,48V216a16,16,0,0,0,16,16H200a16,16,0,0,0,16-16V48A16,16,0,0,0,200,32Zm-72,0a32,32,0,0,1,32,32H96A32,32,0,0,1,128,32Zm72,184H56V48H82.75A47.93,47.93,0,0,0,80,64v8a8,8,0,0,0,8,8h80a8,8,0,0,0,8-8V64a47.93,47.93,0,0,0-2.75-16H200Z"></path></svg><svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" fill="currentColor" viewBox="0 0 256 256" class="absolute top-0 left-0 transition-all opacity-0 scale-50"><path d="M229.66,77.66l-128,128a8,8,0,0,1-11.32,0l-56-56a8,8,0,0,1,11.32-11.32L96,188.69,218.34,66.34a8,8,0,0,1,11.32,11.32Z"></path></svg></div></button></div></div><div class="text-text-500 text-xs p-3.5 pb-0">yaml</div><div class=""><pre class="code-block__code !my-0 !rounded-lg !text-sm !leading-relaxed" style="background: transparent; color: rgb(171, 178, 191); text-shadow: rgba(0, 0, 0, 0.3) 0px 1px; font-family: &quot;Fira Code&quot;, &quot;Fira Mono&quot;, Menlo, Consolas, &quot;DejaVu Sans Mono&quot;, monospace; direction: ltr; text-align: left; white-space: pre; word-spacing: normal; word-break: normal; line-height: 1.5; tab-size: 2; hyphens: none; padding: 1em; margin: 0.5em 0px; overflow: auto; border-radius: 0.3em;"><code class="language-yaml" style="background: transparent; color: rgb(171, 178, 191); text-shadow: rgba(0, 0, 0, 0.3) 0px 1px; font-family: &quot;Fira Code&quot;, &quot;Fira Mono&quot;, Menlo, Consolas, &quot;DejaVu Sans Mono&quot;, monospace; direction: ltr; text-align: left; white-space: pre; word-spacing: normal; word-break: normal; line-height: 1.5; tab-size: 2; hyphens: none;"><span><span class="token key" style="color: rgb(209, 154, 102);">items</span><span class="token" style="color: rgb(171, 178, 191);">:</span><span>
</span></span><span><span>  </span><span class="token key" style="color: rgb(209, 154, 102);">grappling-hook</span><span class="token" style="color: rgb(171, 178, 191);">:</span><span>
</span></span><span><span>    </span><span class="token key" style="color: rgb(209, 154, 102);">enabled</span><span class="token" style="color: rgb(171, 178, 191);">:</span><span> </span><span class="token" style="color: rgb(224, 108, 117);">true</span><span>
</span></span><span><span>    </span><span class="token key" style="color: rgb(209, 154, 102);">slot</span><span class="token" style="color: rgb(171, 178, 191);">:</span><span> </span><span class="token" style="color: rgb(209, 154, 102);">10</span><span>
</span></span><span><span>    </span><span class="token key" style="color: rgb(209, 154, 102);">material</span><span class="token" style="color: rgb(171, 178, 191);">:</span><span> </span><span class="token" style="color: rgb(152, 195, 121);">"FISHING_ROD"</span><span>
</span></span><span><span>    </span><span class="token key" style="color: rgb(209, 154, 102);">display-name</span><span class="token" style="color: rgb(171, 178, 191);">:</span><span> </span><span class="token" style="color: rgb(152, 195, 121);">"&amp;6Grappling Hook"</span><span>
</span></span><span><span>    </span><span class="token key" style="color: rgb(209, 154, 102);">permission</span><span class="token" style="color: rgb(171, 178, 191);">:</span><span> </span><span class="token" style="color: rgb(152, 195, 121);">"lobbyitems.grappling"</span><span>
</span></span><span><span>    </span><span class="token key" style="color: rgb(209, 154, 102);">cooldown-ticks</span><span class="token" style="color: rgb(171, 178, 191);">:</span><span> </span><span class="token" style="color: rgb(209, 154, 102);">60</span><span>
</span></span><span><span>    </span><span class="token key" style="color: rgb(209, 154, 102);">velocity-multiplier</span><span class="token" style="color: rgb(171, 178, 191);">:</span><span> </span><span class="token" style="color: rgb(209, 154, 102);">3.0</span><span>
</span></span><span><span>    </span><span class="token key" style="color: rgb(209, 154, 102);">upward-velocity</span><span class="token" style="color: rgb(171, 178, 191);">:</span><span> </span><span class="token" style="color: rgb(209, 154, 102);">0.9</span></span></code></pre></div></div></pre>
<h4 class="text-base font-bold text-text-100 mt-1" level="4">Double Jump</h4>
<pre><div class="relative group/copy rounded-lg"><div class="sticky opacity-0 group-hover/copy:opacity-100 top-2 py-2 h-12 w-0 float-right"><div class="absolute right-0 h-8 px-2 items-center inline-flex"><button class="inline-flex
  items-center
  justify-center
  relative
  shrink-0
  can-focus
  select-none
  disabled:pointer-events-none
  disabled:opacity-50
  disabled:shadow-none
  disabled:drop-shadow-none text-text-300
          border-transparent
          transition
          font-styrene
          duration-300
          ease-[cubic-bezier(0.165,0.85,0.45,1)]
          hover:bg-bg-400
          aria-pressed:bg-bg-400
          aria-checked:bg-bg-400
          aria-expanded:bg-bg-300
          hover:text-text-100
          aria-pressed:text-text-100
          aria-checked:text-text-100
          aria-expanded:text-text-100 h-8 w-8 rounded-md active:scale-95 backdrop-blur-md" type="button" aria-label="In die Zwischenablage kopieren" data-state="closed"><div class="relative"><svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" fill="currentColor" viewBox="0 0 256 256" class="transition-all opacity-100 scale-100"><path d="M200,32H163.74a47.92,47.92,0,0,0-71.48,0H56A16,16,0,0,0,40,48V216a16,16,0,0,0,16,16H200a16,16,0,0,0,16-16V48A16,16,0,0,0,200,32Zm-72,0a32,32,0,0,1,32,32H96A32,32,0,0,1,128,32Zm72,184H56V48H82.75A47.93,47.93,0,0,0,80,64v8a8,8,0,0,0,8,8h80a8,8,0,0,0,8-8V64a47.93,47.93,0,0,0-2.75-16H200Z"></path></svg><svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" fill="currentColor" viewBox="0 0 256 256" class="absolute top-0 left-0 transition-all opacity-0 scale-50"><path d="M229.66,77.66l-128,128a8,8,0,0,1-11.32,0l-56-56a8,8,0,0,1,11.32-11.32L96,188.69,218.34,66.34a8,8,0,0,1,11.32,11.32Z"></path></svg></div></button></div></div><div class="text-text-500 text-xs p-3.5 pb-0">yaml</div><div class=""><pre class="code-block__code !my-0 !rounded-lg !text-sm !leading-relaxed" style="background: transparent; color: rgb(171, 178, 191); text-shadow: rgba(0, 0, 0, 0.3) 0px 1px; font-family: &quot;Fira Code&quot;, &quot;Fira Mono&quot;, Menlo, Consolas, &quot;DejaVu Sans Mono&quot;, monospace; direction: ltr; text-align: left; white-space: pre; word-spacing: normal; word-break: normal; line-height: 1.5; tab-size: 2; hyphens: none; padding: 1em; margin: 0.5em 0px; overflow: auto; border-radius: 0.3em;"><code class="language-yaml" style="background: transparent; color: rgb(171, 178, 191); text-shadow: rgba(0, 0, 0, 0.3) 0px 1px; font-family: &quot;Fira Code&quot;, &quot;Fira Mono&quot;, Menlo, Consolas, &quot;DejaVu Sans Mono&quot;, monospace; direction: ltr; text-align: left; white-space: pre; word-spacing: normal; word-break: normal; line-height: 1.5; tab-size: 2; hyphens: none;"><span><span>  </span><span class="token key" style="color: rgb(209, 154, 102);">double-jump</span><span class="token" style="color: rgb(171, 178, 191);">:</span><span>
</span></span><span><span>    </span><span class="token key" style="color: rgb(209, 154, 102);">enabled</span><span class="token" style="color: rgb(171, 178, 191);">:</span><span> </span><span class="token" style="color: rgb(224, 108, 117);">true</span><span>
</span></span><span><span>    </span><span class="token key" style="color: rgb(209, 154, 102);">slot</span><span class="token" style="color: rgb(171, 178, 191);">:</span><span> </span><span class="token" style="color: rgb(209, 154, 102);">13</span><span>
</span></span><span><span>    </span><span class="token key" style="color: rgb(209, 154, 102);">material</span><span class="token" style="color: rgb(171, 178, 191);">:</span><span> </span><span class="token" style="color: rgb(152, 195, 121);">"FEATHER"</span><span>
</span></span><span><span>    </span><span class="token key" style="color: rgb(209, 154, 102);">display-name</span><span class="token" style="color: rgb(171, 178, 191);">:</span><span> </span><span class="token" style="color: rgb(152, 195, 121);">"&amp;6Double Jump"</span><span>
</span></span><span><span>    </span><span class="token key" style="color: rgb(209, 154, 102);">permission</span><span class="token" style="color: rgb(171, 178, 191);">:</span><span> </span><span class="token" style="color: rgb(152, 195, 121);">"lobbyitems.doublejump"</span><span>
</span></span><span><span>    </span><span class="token key" style="color: rgb(209, 154, 102);">cooldown-ticks</span><span class="token" style="color: rgb(171, 178, 191);">:</span><span> </span><span class="token" style="color: rgb(209, 154, 102);">60</span><span>
</span></span><span><span>    </span><span class="token key" style="color: rgb(209, 154, 102);">jump-height</span><span class="token" style="color: rgb(171, 178, 191);">:</span><span> </span><span class="token" style="color: rgb(209, 154, 102);">1.25</span><span>
</span></span><span><span>    </span><span class="token key" style="color: rgb(209, 154, 102);">horizontal-boost</span><span class="token" style="color: rgb(171, 178, 191);">:</span><span> </span><span class="token" style="color: rgb(209, 154, 102);">2.5</span><span>
</span></span><span><span>    </span><span class="token key" style="color: rgb(209, 154, 102);">sound</span><span class="token" style="color: rgb(171, 178, 191);">:</span><span> </span><span class="token" style="color: rgb(152, 195, 121);">"ENTITY_ENDER_DRAGON_FLAP"</span></span></code></pre></div></div></pre>
<h4 class="text-base font-bold text-text-100 mt-1" level="4">Elytra Boost</h4>
<pre><div class="relative group/copy rounded-lg"><div class="sticky opacity-0 group-hover/copy:opacity-100 top-2 py-2 h-12 w-0 float-right"><div class="absolute right-0 h-8 px-2 items-center inline-flex"><button class="inline-flex
  items-center
  justify-center
  relative
  shrink-0
  can-focus
  select-none
  disabled:pointer-events-none
  disabled:opacity-50
  disabled:shadow-none
  disabled:drop-shadow-none text-text-300
          border-transparent
          transition
          font-styrene
          duration-300
          ease-[cubic-bezier(0.165,0.85,0.45,1)]
          hover:bg-bg-400
          aria-pressed:bg-bg-400
          aria-checked:bg-bg-400
          aria-expanded:bg-bg-300
          hover:text-text-100
          aria-pressed:text-text-100
          aria-checked:text-text-100
          aria-expanded:text-text-100 h-8 w-8 rounded-md active:scale-95 backdrop-blur-md" type="button" aria-label="In die Zwischenablage kopieren" data-state="closed"><div class="relative"><svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" fill="currentColor" viewBox="0 0 256 256" class="transition-all opacity-100 scale-100"><path d="M200,32H163.74a47.92,47.92,0,0,0-71.48,0H56A16,16,0,0,0,40,48V216a16,16,0,0,0,16,16H200a16,16,0,0,0,16-16V48A16,16,0,0,0,200,32Zm-72,0a32,32,0,0,1,32,32H96A32,32,0,0,1,128,32Zm72,184H56V48H82.75A47.93,47.93,0,0,0,80,64v8a8,8,0,0,0,8,8h80a8,8,0,0,0,8-8V64a47.93,47.93,0,0,0-2.75-16H200Z"></path></svg><svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" fill="currentColor" viewBox="0 0 256 256" class="absolute top-0 left-0 transition-all opacity-0 scale-50"><path d="M229.66,77.66l-128,128a8,8,0,0,1-11.32,0l-56-56a8,8,0,0,1,11.32-11.32L96,188.69,218.34,66.34a8,8,0,0,1,11.32,11.32Z"></path></svg></div></button></div></div><div class="text-text-500 text-xs p-3.5 pb-0">yaml</div><div class=""><pre class="code-block__code !my-0 !rounded-lg !text-sm !leading-relaxed" style="background: transparent; color: rgb(171, 178, 191); text-shadow: rgba(0, 0, 0, 0.3) 0px 1px; font-family: &quot;Fira Code&quot;, &quot;Fira Mono&quot;, Menlo, Consolas, &quot;DejaVu Sans Mono&quot;, monospace; direction: ltr; text-align: left; white-space: pre; word-spacing: normal; word-break: normal; line-height: 1.5; tab-size: 2; hyphens: none; padding: 1em; margin: 0.5em 0px; overflow: auto; border-radius: 0.3em;"><code class="language-yaml" style="background: transparent; color: rgb(171, 178, 191); text-shadow: rgba(0, 0, 0, 0.3) 0px 1px; font-family: &quot;Fira Code&quot;, &quot;Fira Mono&quot;, Menlo, Consolas, &quot;DejaVu Sans Mono&quot;, monospace; direction: ltr; text-align: left; white-space: pre; word-spacing: normal; word-break: normal; line-height: 1.5; tab-size: 2; hyphens: none;"><span><span>  </span><span class="token key" style="color: rgb(209, 154, 102);">elytra</span><span class="token" style="color: rgb(171, 178, 191);">:</span><span>
</span></span><span><span>    </span><span class="token key" style="color: rgb(209, 154, 102);">enabled</span><span class="token" style="color: rgb(171, 178, 191);">:</span><span> </span><span class="token" style="color: rgb(224, 108, 117);">true</span><span>
</span></span><span><span>    </span><span class="token key" style="color: rgb(209, 154, 102);">slot</span><span class="token" style="color: rgb(171, 178, 191);">:</span><span> </span><span class="token" style="color: rgb(209, 154, 102);">16</span><span>
</span></span><span><span>    </span><span class="token key" style="color: rgb(209, 154, 102);">material</span><span class="token" style="color: rgb(171, 178, 191);">:</span><span> </span><span class="token" style="color: rgb(152, 195, 121);">"ELYTRA"</span><span>
</span></span><span><span>    </span><span class="token key" style="color: rgb(209, 154, 102);">display-name</span><span class="token" style="color: rgb(171, 178, 191);">:</span><span> </span><span class="token" style="color: rgb(152, 195, 121);">"&amp;6Elytra"</span><span>
</span></span><span><span>    </span><span class="token key" style="color: rgb(209, 154, 102);">permission</span><span class="token" style="color: rgb(171, 178, 191);">:</span><span> </span><span class="token" style="color: rgb(152, 195, 121);">"lobbyitems.elytra"</span><span>
</span></span><span><span>    </span><span class="token key" style="color: rgb(209, 154, 102);">boost-duration-ticks</span><span class="token" style="color: rgb(171, 178, 191);">:</span><span> </span><span class="token" style="color: rgb(209, 154, 102);">100</span><span>
</span></span><span><span>    </span><span class="token key" style="color: rgb(209, 154, 102);">boost-velocity</span><span class="token" style="color: rgb(171, 178, 191);">:</span><span> </span><span class="token" style="color: rgb(209, 154, 102);">1.25</span></span></code></pre></div></div></pre>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5" level="3">World Restrictions</h3>
<p class="whitespace-normal break-words">You can restrict cosmetics to specific worlds:</p>
<pre><div class="relative group/copy rounded-lg"><div class="sticky opacity-0 group-hover/copy:opacity-100 top-2 py-2 h-12 w-0 float-right"><div class="absolute right-0 h-8 px-2 items-center inline-flex"><button class="inline-flex
  items-center
  justify-center
  relative
  shrink-0
  can-focus
  select-none
  disabled:pointer-events-none
  disabled:opacity-50
  disabled:shadow-none
  disabled:drop-shadow-none text-text-300
          border-transparent
          transition
          font-styrene
          duration-300
          ease-[cubic-bezier(0.165,0.85,0.45,1)]
          hover:bg-bg-400
          aria-pressed:bg-bg-400
          aria-checked:bg-bg-400
          aria-expanded:bg-bg-300
          hover:text-text-100
          aria-pressed:text-text-100
          aria-checked:text-text-100
          aria-expanded:text-text-100 h-8 w-8 rounded-md active:scale-95 backdrop-blur-md" type="button" aria-label="In die Zwischenablage kopieren" data-state="closed"><div class="relative"><svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" fill="currentColor" viewBox="0 0 256 256" class="transition-all opacity-100 scale-100"><path d="M200,32H163.74a47.92,47.92,0,0,0-71.48,0H56A16,16,0,0,0,40,48V216a16,16,0,0,0,16,16H200a16,16,0,0,0,16-16V48A16,16,0,0,0,200,32Zm-72,0a32,32,0,0,1,32,32H96A32,32,0,0,1,128,32Zm72,184H56V48H82.75A47.93,47.93,0,0,0,80,64v8a8,8,0,0,0,8,8h80a8,8,0,0,0,8-8V64a47.93,47.93,0,0,0-2.75-16H200Z"></path></svg><svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" fill="currentColor" viewBox="0 0 256 256" class="absolute top-0 left-0 transition-all opacity-0 scale-50"><path d="M229.66,77.66l-128,128a8,8,0,0,1-11.32,0l-56-56a8,8,0,0,1,11.32-11.32L96,188.69,218.34,66.34a8,8,0,0,1,11.32,11.32Z"></path></svg></div></button></div></div><div class="text-text-500 text-xs p-3.5 pb-0">yaml</div><div class=""><pre class="code-block__code !my-0 !rounded-lg !text-sm !leading-relaxed" style="background: transparent; color: rgb(171, 178, 191); text-shadow: rgba(0, 0, 0, 0.3) 0px 1px; font-family: &quot;Fira Code&quot;, &quot;Fira Mono&quot;, Menlo, Consolas, &quot;DejaVu Sans Mono&quot;, monospace; direction: ltr; text-align: left; white-space: pre; word-spacing: normal; word-break: normal; line-height: 1.5; tab-size: 2; hyphens: none; padding: 1em; margin: 0.5em 0px; overflow: auto; border-radius: 0.3em;"><code class="language-yaml" style="background: transparent; color: rgb(171, 178, 191); text-shadow: rgba(0, 0, 0, 0.3) 0px 1px; font-family: &quot;Fira Code&quot;, &quot;Fira Mono&quot;, Menlo, Consolas, &quot;DejaVu Sans Mono&quot;, monospace; direction: ltr; text-align: left; white-space: pre; word-spacing: normal; word-break: normal; line-height: 1.5; tab-size: 2; hyphens: none;"><span><span class="token key" style="color: rgb(209, 154, 102);">cosmetics</span><span class="token" style="color: rgb(171, 178, 191);">:</span><span>
</span></span><span><span>  </span><span class="token key" style="color: rgb(209, 154, 102);">allowed-worlds</span><span class="token" style="color: rgb(171, 178, 191);">:</span><span>
</span></span><span><span>    </span><span class="token" style="color: rgb(171, 178, 191);">-</span><span> </span><span class="token" style="color: rgb(152, 195, 121);">"world"</span><span>
</span></span><span><span>    </span><span class="token" style="color: rgb(171, 178, 191);">-</span><span> </span><span class="token" style="color: rgb(152, 195, 121);">"lobby"</span></span></code></pre></div></div></pre>
<p class="whitespace-normal break-words"><em>Leave empty for all worlds</em></p>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5" level="3">Custom Item Names</h3>
<p class="whitespace-normal break-words">Configure the display names of cosmetic items:</p>
<pre><div class="relative group/copy rounded-lg"><div class="sticky opacity-0 group-hover/copy:opacity-100 top-2 py-2 h-12 w-0 float-right"><div class="absolute right-0 h-8 px-2 items-center inline-flex"><button class="inline-flex
  items-center
  justify-center
  relative
  shrink-0
  can-focus
  select-none
  disabled:pointer-events-none
  disabled:opacity-50
  disabled:shadow-none
  disabled:drop-shadow-none text-text-300
          border-transparent
          transition
          font-styrene
          duration-300
          ease-[cubic-bezier(0.165,0.85,0.45,1)]
          hover:bg-bg-400
          aria-pressed:bg-bg-400
          aria-checked:bg-bg-400
          aria-expanded:bg-bg-300
          hover:text-text-100
          aria-pressed:text-text-100
          aria-checked:text-text-100
          aria-expanded:text-text-100 h-8 w-8 rounded-md active:scale-95 backdrop-blur-md" type="button" aria-label="In die Zwischenablage kopieren" data-state="closed"><div class="relative"><svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" fill="currentColor" viewBox="0 0 256 256" class="transition-all opacity-100 scale-100"><path d="M200,32H163.74a47.92,47.92,0,0,0-71.48,0H56A16,16,0,0,0,40,48V216a16,16,0,0,0,16,16H200a16,16,0,0,0,16-16V48A16,16,0,0,0,200,32Zm-72,0a32,32,0,0,1,32,32H96A32,32,0,0,1,128,32Zm72,184H56V48H82.75A47.93,47.93,0,0,0,80,64v8a8,8,0,0,0,8,8h80a8,8,0,0,0,8-8V64a47.93,47.93,0,0,0-2.75-16H200Z"></path></svg><svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" fill="currentColor" viewBox="0 0 256 256" class="absolute top-0 left-0 transition-all opacity-0 scale-50"><path d="M229.66,77.66l-128,128a8,8,0,0,1-11.32,0l-56-56a8,8,0,0,1,11.32-11.32L96,188.69,218.34,66.34a8,8,0,0,1,11.32,11.32Z"></path></svg></div></button></div></div><div class="text-text-500 text-xs p-3.5 pb-0">yaml</div><div class=""><pre class="code-block__code !my-0 !rounded-lg !text-sm !leading-relaxed" style="background: transparent; color: rgb(171, 178, 191); text-shadow: rgba(0, 0, 0, 0.3) 0px 1px; font-family: &quot;Fira Code&quot;, &quot;Fira Mono&quot;, Menlo, Consolas, &quot;DejaVu Sans Mono&quot;, monospace; direction: ltr; text-align: left; white-space: pre; word-spacing: normal; word-break: normal; line-height: 1.5; tab-size: 2; hyphens: none; padding: 1em; margin: 0.5em 0px; overflow: auto; border-radius: 0.3em;"><code class="language-yaml" style="background: transparent; color: rgb(171, 178, 191); text-shadow: rgba(0, 0, 0, 0.3) 0px 1px; font-family: &quot;Fira Code&quot;, &quot;Fira Mono&quot;, Menlo, Consolas, &quot;DejaVu Sans Mono&quot;, monospace; direction: ltr; text-align: left; white-space: pre; word-spacing: normal; word-break: normal; line-height: 1.5; tab-size: 2; hyphens: none;"><span><span class="token key" style="color: rgb(209, 154, 102);">cosmetics</span><span class="token" style="color: rgb(171, 178, 191);">:</span><span>
</span></span><span><span>  </span><span class="token key" style="color: rgb(209, 154, 102);">item-names</span><span class="token" style="color: rgb(171, 178, 191);">:</span><span>
</span></span><span><span>    </span><span class="token key" style="color: rgb(209, 154, 102);">elytra</span><span class="token" style="color: rgb(171, 178, 191);">:</span><span> </span><span class="token" style="color: rgb(152, 195, 121);">"&amp;bCosmetic Elytra"</span><span>
</span></span><span><span>    </span><span class="token key" style="color: rgb(209, 154, 102);">grappling-hook</span><span class="token" style="color: rgb(171, 178, 191);">:</span><span> </span><span class="token" style="color: rgb(152, 195, 121);">"&amp;bCosmetic Grappling Hook"</span><span>
</span></span><span><span>    </span><span class="token key" style="color: rgb(209, 154, 102);">double-jump</span><span class="token" style="color: rgb(171, 178, 191);">:</span><span> </span><span class="token" style="color: rgb(152, 195, 121);">"&amp;bCosmetic Double Jump"</span></span></code></pre></div></div></pre>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5" level="3">Messages &amp; Sounds</h3>
<pre><div class="relative group/copy rounded-lg"><div class="sticky opacity-0 group-hover/copy:opacity-100 top-2 py-2 h-12 w-0 float-right"><div class="absolute right-0 h-8 px-2 items-center inline-flex"><button class="inline-flex
  items-center
  justify-center
  relative
  shrink-0
  can-focus
  select-none
  disabled:pointer-events-none
  disabled:opacity-50
  disabled:shadow-none
  disabled:drop-shadow-none text-text-300
          border-transparent
          transition
          font-styrene
          duration-300
          ease-[cubic-bezier(0.165,0.85,0.45,1)]
          hover:bg-bg-400
          aria-pressed:bg-bg-400
          aria-checked:bg-bg-400
          aria-expanded:bg-bg-300
          hover:text-text-100
          aria-pressed:text-text-100
          aria-checked:text-text-100
          aria-expanded:text-text-100 h-8 w-8 rounded-md active:scale-95 backdrop-blur-md" type="button" aria-label="In die Zwischenablage kopieren" data-state="closed"><div class="relative"><svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" fill="currentColor" viewBox="0 0 256 256" class="transition-all opacity-100 scale-100"><path d="M200,32H163.74a47.92,47.92,0,0,0-71.48,0H56A16,16,0,0,0,40,48V216a16,16,0,0,0,16,16H200a16,16,0,0,0,16-16V48A16,16,0,0,0,200,32Zm-72,0a32,32,0,0,1,32,32H96A32,32,0,0,1,128,32Zm72,184H56V48H82.75A47.93,47.93,0,0,0,80,64v8a8,8,0,0,0,8,8h80a8,8,0,0,0,8-8V64a47.93,47.93,0,0,0-2.75-16H200Z"></path></svg><svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" fill="currentColor" viewBox="0 0 256 256" class="absolute top-0 left-0 transition-all opacity-0 scale-50"><path d="M229.66,77.66l-128,128a8,8,0,0,1-11.32,0l-56-56a8,8,0,0,1,11.32-11.32L96,188.69,218.34,66.34a8,8,0,0,1,11.32,11.32Z"></path></svg></div></button></div></div><div class="text-text-500 text-xs p-3.5 pb-0">yaml</div><div class=""><pre class="code-block__code !my-0 !rounded-lg !text-sm !leading-relaxed" style="background: transparent; color: rgb(171, 178, 191); text-shadow: rgba(0, 0, 0, 0.3) 0px 1px; font-family: &quot;Fira Code&quot;, &quot;Fira Mono&quot;, Menlo, Consolas, &quot;DejaVu Sans Mono&quot;, monospace; direction: ltr; text-align: left; white-space: pre; word-spacing: normal; word-break: normal; line-height: 1.5; tab-size: 2; hyphens: none; padding: 1em; margin: 0.5em 0px; overflow: auto; border-radius: 0.3em;"><code class="language-yaml" style="background: transparent; color: rgb(171, 178, 191); text-shadow: rgba(0, 0, 0, 0.3) 0px 1px; font-family: &quot;Fira Code&quot;, &quot;Fira Mono&quot;, Menlo, Consolas, &quot;DejaVu Sans Mono&quot;, monospace; direction: ltr; text-align: left; white-space: pre; word-spacing: normal; word-break: normal; line-height: 1.5; tab-size: 2; hyphens: none;"><span><span class="token key" style="color: rgb(209, 154, 102);">messages</span><span class="token" style="color: rgb(171, 178, 191);">:</span><span>
</span></span><span><span>  </span><span class="token key" style="color: rgb(209, 154, 102);">cosmetic-activated</span><span class="token" style="color: rgb(171, 178, 191);">:</span><span> </span><span class="token" style="color: rgb(152, 195, 121);">"&amp;aCosmetic activated!"</span><span>
</span></span><span><span>  </span><span class="token key" style="color: rgb(209, 154, 102);">no-permission</span><span class="token" style="color: rgb(171, 178, 191);">:</span><span> </span><span class="token" style="color: rgb(152, 195, 121);">"&amp;cYou don't have permission to use this!"</span><span>
</span></span><span><span>  </span><span class="token key" style="color: rgb(209, 154, 102);">box-received</span><span class="token" style="color: rgb(171, 178, 191);">:</span><span> </span><span class="token" style="color: rgb(152, 195, 121);">"&amp;aYou received a Cosmetic Box! Right-click to open."</span><span>
</span></span><span>
</span><span><span></span><span class="token key" style="color: rgb(209, 154, 102);">sounds</span><span class="token" style="color: rgb(171, 178, 191);">:</span><span>
</span></span><span><span>  </span><span class="token key" style="color: rgb(209, 154, 102);">success</span><span class="token" style="color: rgb(171, 178, 191);">:</span><span> </span><span class="token" style="color: rgb(152, 195, 121);">"ENTITY_PLAYER_LEVELUP"</span><span>
</span></span><span><span>  </span><span class="token key" style="color: rgb(209, 154, 102);">error</span><span class="token" style="color: rgb(171, 178, 191);">:</span><span> </span><span class="token" style="color: rgb(152, 195, 121);">"BLOCK_NOTE_BLOCK_BASS"</span></span></code></pre></div></div></pre>
<hr>
<h2 class="text-xl font-bold text-text-100 mt-1 -mb-0.5" level="2">Commands &amp; Permissions</h2>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5" level="3">Commands</h3>
<pre class="font-styrene border-border-100/50 overflow-x-scroll w-full rounded border-[0.5px] shadow-[0_2px_12px_hsl(var(--always-black)/5%)]">
Command | Description | Permission
-- | -- | --
/lobbyitems | Opens the cosmetic selection GUI | lobbyitems.cosmeticbox

</pre>
<hr>
<h2 class="text-xl font-bold text-text-100 mt-1 -mb-0.5" level="2">Features</h2>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5" level="3">🎣 Grappling Hook</h3>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0"><strong>Functionality</strong>: Pull yourself towards blocks by right-clicking with a fishing rod</li>
<li class="whitespace-normal break-words" index="1"><strong>Configurable</strong>: Velocity, upward force, and cooldown</li>
<li class="whitespace-normal break-words" index="2"><strong>Usage</strong>: Right-click to cast hook, automatically pulls when hitting a block</li>
</ul>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5" level="3">🪶 Double Jump</h3>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0"><strong>Functionality</strong>: Launch yourself forward and upward</li>
<li class="whitespace-normal break-words" index="1"><strong>Configurable</strong>: Jump height, horizontal boost, sound effect, and cooldown</li>
<li class="whitespace-normal break-words" index="2"><strong>Usage</strong>: Right-click with feather item while looking in desired direction</li>
</ul>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5" level="3">🪽 Elytra Boost</h3>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0"><strong>Functionality</strong>: Boost your elytra flight speed while sneaking</li>
<li class="whitespace-normal break-words" index="1"><strong>Configurable</strong>: Boost velocity, duration, and particle effects</li>
<li class="whitespace-normal break-words" index="2"><strong>Usage</strong>: Equip elytra, start gliding, then hold sneak to boost</li>
</ul>
<h3 class="text-lg font-bold text-text-100 mt-1 -mb-1.5" level="3">📦 Cosmetic Box</h3>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-1.5 pl-7" depth="0">
<li class="whitespace-normal break-words" index="0"><strong>Auto-give on join</strong>: Configurable per world</li>
<li class="whitespace-normal break-words" index="1"><strong>GUI Selection</strong>: Beautiful interface for choosing cosmetics</li>
<li class="whitespace-normal break-words" index="2"><strong>Inventory slot</strong>: Configurable placement</li>
<li class="whitespace-normal break-words" index="3"><strong>Custom lore</strong>: Fully customizable description</li></ul><!--EndFragment-->
</body>
</html>LobbyItems Plugin Wiki
Welcome to the LobbyItems plugin wiki! This plugin provides customizable lobby cosmetics for Minecraft servers, including grappling hooks, double jump, and elytra boost functionality.
Table of Contents

[Installation](https://github.com/DerDerNichtKann/LobbyItems/wiki/_new#installation)
[Configuration](https://github.com/DerDerNichtKann/LobbyItems/wiki/_new#configuration)
[Commands & Permissions](https://github.com/DerDerNichtKann/LobbyItems/wiki/_new#commands--permissions)
[Features](https://github.com/DerDerNichtKann/LobbyItems/wiki/_new#features)
[API Documentation](https://github.com/DerDerNichtKann/LobbyItems/wiki/_new#api-documentation)
[Troubleshooting](https://github.com/DerDerNichtKann/LobbyItems/wiki/_new#troubleshooting)


Installation
Requirements

Minecraft Version: 1.16+ (Paper/Spigot)
Java Version: 8+

Setup

Download the latest release from the [Releases](https://github.com/DerDerNichtKann/releases) page
Place the .jar file in your server's plugins folder
Restart your server
Configure the plugin in plugins/LobbyItems/config.yml
Reload the plugin or restart the server


Configuration
The plugin is fully configurable through the config.yml file. Below are the main configuration sections:
Cosmetic Box Settings
yamlcosmetic-box:
  permission: "lobbyitems.cosmeticbox"
  material: "ENDER_CHEST"
  display-name: "&6&lCosmetic Box"
  lore:
    - "&7Right-click to open"
    - "&6Choose your lobby items!"
  use-in-worlds:
    - "world"
  give-on-join:
    enabled: true
    worlds:
      - "world"
    slot: 8
    send-message: true
GUI Configuration
yamlgui:
  title: "&9&lLobby Items"
  size: 27
  filler:
    row-0:
      material: "LIGHT_BLUE_STAINED_GLASS_PANE"
    row-1:
      material: "CYAN_STAINED_GLASS_PANE"
    row-2:
      material: "BLUE_STAINED_GLASS_PANE"
Cosmetic Items
Grappling Hook
yamlitems:
  grappling-hook:
    enabled: true
    slot: 10
    material: "FISHING_ROD"
    display-name: "&6Grappling Hook"
    permission: "lobbyitems.grappling"
    cooldown-ticks: 60
    velocity-multiplier: 3.0
    upward-velocity: 0.9
Double Jump
yaml  double-jump:
    enabled: true
    slot: 13
    material: "FEATHER"
    display-name: "&6Double Jump"
    permission: "lobbyitems.doublejump"
    cooldown-ticks: 60
    jump-height: 1.25
    horizontal-boost: 2.5
    sound: "ENTITY_ENDER_DRAGON_FLAP"
Elytra Boost
yaml  elytra:
    enabled: true
    slot: 16
    material: "ELYTRA"
    display-name: "&6Elytra"
    permission: "lobbyitems.elytra"
    boost-duration-ticks: 100
    boost-velocity: 1.25
World Restrictions
You can restrict cosmetics to specific worlds:
yamlcosmetics:
  allowed-worlds:
    - "world"
    - "lobby"
Leave empty for all worlds
Custom Item Names
Configure the display names of cosmetic items:
yamlcosmetics:
  item-names:
    elytra: "&bCosmetic Elytra"
    grappling-hook: "&bCosmetic Grappling Hook"
    double-jump: "&bCosmetic Double Jump"
Messages & Sounds
yamlmessages:
  cosmetic-activated: "&aCosmetic activated!"
  no-permission: "&cYou don't have permission to use this!"
  box-received: "&aYou received a Cosmetic Box! Right-click to open."

sounds:
  success: "ENTITY_PLAYER_LEVELUP"
  error: "BLOCK_NOTE_BLOCK_BASS"

Commands & Permissions
Commands
CommandDescriptionPermission/lobbyitemsOpens the cosmetic selection GUIlobbyitems.cosmeticbox
Permissions
PermissionDescriptionDefaultlobbyitems.cosmeticboxAccess to cosmetic boxoplobbyitems.grapplingUse grappling hookoplobbyitems.doublejumpUse double jumpoplobbyitems.elytraUse elytra boostop

Features
🎣 Grappling Hook

Functionality: Pull yourself towards blocks by right-clicking with a fishing rod
Configurable: Velocity, upward force, and cooldown
Usage: Right-click to cast hook, automatically pulls when hitting a block

🪶 Double Jump

Functionality: Launch yourself forward and upward
Configurable: Jump height, horizontal boost, sound effect, and cooldown
Usage: Right-click with feather item while looking in desired direction

🪽 Elytra Boost

Functionality: Boost your elytra flight speed while sneaking
Configurable: Boost velocity, duration, and particle effects
Usage: Equip elytra, start gliding, then hold sneak to boost

📦 Cosmetic Box

Auto-give on join: Configurable per world
GUI Selection: Beautiful interface for choosing cosmetics
Inventory slot: Configurable placement
Custom lore: Fully customizable description