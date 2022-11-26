## A quick note about editors:

Gen uses `{EDITOR:-vi}` to check if a user has set the environmental variable `$EDITOR`. If unset, gen will default to Vi, which in many cases is logically linked to VIM. Selecting `-e` will assign `$EDITOR` to the editor you input (nano, emacs, etc) for the duration of the script. After execution your environmental variable will remain unchanged.

In the case that a user doesn't have either Vi/VIM installed, it is recommended that they set their `$EDITOR` variable in the `.profile` or `.bashrc` or continue to use `-e` to manually select your editor.

## Example:
`# .profile` <br>
`EDITOR=/usr/bin/ed` <br>
`export EDITOR` <br>
or <br>
`# .bashrc` <br>
`export EDITOR=/usr/bin/nano`



