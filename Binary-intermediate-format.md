## THE BINARY INTERMEDIATE FORMAT _(todo: figure out a better name)_

This format acts as a language-agnostic format for storing show data.
While it is implemented in Java, since it doesn't rely on anything language-specific like RR-Engine's `rshow` files do, it allows you to read and do whatever you'd like with them even in a language like Rust!
You could write your own show editor, or provide a way to export to this format in your RR Engine mod.

### It is gibberish!
Fear not, that is just compression.
It's currently compressed using `GZip`, but this might be outdated when you're reading this. For more info check out [RshowMiddleware](https://github.com/FlooferLand/RshowMiddleware) _(C#)_ or [Showbiz-Show-Formwat](https://github.com/FlooferLand/Showbiz-Show-Format) _(Java)_
There is an idea that might happen in the future to make the format a `7z` file, storing the wave audio, signal data, and video data all inside that `7z` file.

### How does it work??
![image](https://github.com/FlooferLand/Showbiz-Mod/assets/76737186/2136b6f1-b551-4305-ad02-41b27bd5cd2f)
Each section of the format starts out with its own separate identifier/header.
"SHWID" _(might be changed to BLOCKID in the future)_, an empty byte, and the ID of the section _(in that case its `1A 00`)_
_The `1A` ID section may be moved one byte to the left in the future_

As of now, these are the IDs:
- `1A` for "Signal"
- `2A` for "Audio"
- `3A` for "Video"
_(The sections/blocks in the files are all in that exact order by default for convenience)_

At address 0x08 there are 8 bytes _(in little endian)_ for storing the length of the section _(`42 81 12 00 00 00 00 00` in the screenshot, which is 1212738 bytes long)_

### Yay!
You should now understand how the format works.
I personally recommend using [ImHex](https://github.com/WerWolv/ImHex) for editing these by hand, but any Hex editor should do fine!
