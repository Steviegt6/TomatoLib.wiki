# Introduction
_TomatoLib_ is my personal library, and, as a result, will update frequently as I delve into new things. Due to this, there are many cases where changes I make may result in mods depending on previous versions breaking once the mod is updated.
I will try to refrain from making any lethal changes, but obsolete or otherwise legacy members will be removed with time no matter what.

## Version Hisory

### 1.0.1
This mod is now built underneath the normal root directory, and is designed to be used as a `git` submodule. A clone of tML's `UIHoverImage` was added as well, along-side a static `HookHelper` class for aiding in creating IL edits and detours using MonoMod.

### 1.0.0
Initial release of the library, has reflection caching, `IModLogger` logging, glow-mask repositories, and some helper methods.