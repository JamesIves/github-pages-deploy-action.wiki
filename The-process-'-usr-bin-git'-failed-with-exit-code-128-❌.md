# `The process '/usr/bin/git' failed with exit code 128 ❌`

This is a generic message thrown by git whenever it encounters an error. The source of this error message will come right before this message in the workflow logs and will not be highlighted in red text.

In order to see the true error message behind this please set the `SILENT` param to `false`. This is the default behavior if it's not included. 