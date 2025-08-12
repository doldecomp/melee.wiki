Name|Description|Symbol size|`const`?|Initialized?|Usage
-|-|-|-|-|-
`.text`|Code|Any|||All code goes here
`.data`|General writable data|&gt; 8 bytes|:x:|:heavy_check_mark:|String literals, mutable structs with an initial value
`.sdata`|Small data|&le; 8 bytes|:x:|:heavy_check_mark:|Small (0-7 characters) string literals, global counter variables that are initialized
`.rodata`|Read-only data|&gt; 8 bytes|:heavy_check_mark:|:heavy_check_mark:|Immutable structs, often happens with `Vec3`
`.sdata2`|Small read-only data|&le; 8 bytes|:heavy_check_mark:|:heavy_check_mark:|Float literals, numeric constants
`.bss`|Block starting symbol|&gt; 8 bytes|:x:|:x:|Structs and arrays that get their values at runtime (often from `.dat` files on disc)
`.sbss`|Small block starting symbol|&le; 8 bytes|:x:|:x:|Uninitialized global counter variables, variable pointers