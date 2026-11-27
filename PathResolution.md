# Path resolution

When handling files, the soitcos language handles the path like this.

If the path starts with a `/`, il will look relitvely to directory the command is being run. So if you use `/foo.txt` in `~/documents/bar/baz.txt`, imported and run from `~/documents/bar` it will look for `~/documents/bar/foo.txt`

If not, it will look for a file relative to the file which contains the code. So if you use `foo.txt` in `~/documents/bar/baz.txt`, importedand run from `~/documents/bar` it will look for `~/documents/bar/baz/foo.txt`
