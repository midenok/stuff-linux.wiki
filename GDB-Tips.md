### `substitute-path` when using separate debug symbols

[Source:](https://grep.be/blog/en/computer/code/gdb_substitute_path/)

Additionally, it doesn't work when the debugging symbols are in a separate file (as implemented by dh_strip), amongst others.

But no worries! There's a simple solution. Rather than using strings, use readelf -w instead, and grep for DW_AT_comp_dir, which will give you the correct source directory to substitute.