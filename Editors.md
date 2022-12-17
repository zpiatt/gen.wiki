## A quick note about editors

`Gen` defaults to the environmental variable: `$EDITOR`. If unset, `gen` will default to `Vi`, which in many cases is logically linked to `VIM`. Selecting `-e` will assign `$EDITOR` to the chosen editor for the duration of the script. Your environmental variable will remain unchanged.

In the case that a user doesn't have `$EDITOR` set nor `Vi` installed, `gen` will execute a `find` within `/usr/bin` and select the first editor located from the following list: `emacs, mc, micro, nano, ne, nvim, vim`. If this behavior is undesired, it is recommended that you set your `$EDITOR` variable in the `.profile` or `.bashrc` or continue to use `-e` to manually select your editor.

## Example
`# .profile` <br>
`EDITOR=/usr/bin/ed` <br>
`export EDITOR` <br>
or <br>
`# .bashrc` <br>
`export EDITOR=/usr/bin/nano`



