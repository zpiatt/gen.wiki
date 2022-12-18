## A quick note about editors

`Gen` defaults to the environmental variable: `$EDITOR`. You may manually select an editor using `-e`. This will assign `$EDITOR` to the chosen editor for the duration of the script leaving your environmental variable unchanged.

In the case that you don't have `$EDITOR` set and don't select `-e`, `gen` will execute a `find` within `/usr/bin` and select the first editor located from the following list: `emacs, mc, micro, nano, ne, nvim, vim, vi`. If this behavior is undesired, it is recommended that you set your `$EDITOR` variable in the `.profile` or `.bashrc` or continue to use `-e` to manually select your editor.

I realize I didn't make the list all-inclusive. In practice `find` will likely select the first editor installed alphabetically. If your favorite editor isn't listed above, please set your environmental variable as below:

## Example
`# .profile` <br>
`EDITOR=/usr/bin/ed` <br>
`export EDITOR` <br>
or <br>
`# .bashrc` <br>
`export EDITOR=/usr/bin/nano`