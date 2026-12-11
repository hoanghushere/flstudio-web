# LoopCraft Web

Static WASM build of [storytold/loopcraft](https://github.com/storytold/loopcraft) (MIT OR Apache-2.0), built with trunk from `apps/loopcraft-web`, hosted on Vercel so it can be opened in Chromium NX on a Nintendo Switch. Add `?demo` to the URL for the demo song. Note: the web build cannot open/save files yet.

Safari audio fix: ScriptProcessor 1 input channel, getChannelData instead of copyToChannel, AudioContext resume on capture-phase pointer/key/click.
