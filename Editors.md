## A quick note about editors

`Gen` checks the environmental variables: `$VISUAL` and `$EDITOR`. You may manually select an editor using `-e`. This will assign a local variable (`$editor`) to the chosen editor for the duration of the script leaving any environmental variables unchanged.

In the case that you don't have `$VISUAL` or `$EDITOR` set and don't select `-e`, `gen` will execute `which` to search your `$PATH` and select the first editor found in the following list: `nano, vi, ed`. This is meant to ensure that an editor launches. If this behavior is undesired, it is recommended that you set a `$VISUAL` or `$EDITOR` variable in the `.profile` or `.bashrc` or continue to use `-e` to manually select your editor.

I realize I didn't make the list all-inclusive. I didn't make any value judgements regarding editors, only tried to ensure an editor will launch regardless of distro/shell. I believe my current method is in line with how other command line tools (`git`, `visudo`, `less`, etc.) select an editor. If your favorite editor isn't listed above, please set your environmental variable as below:

## Example
`# .profile` <br>
`EDITOR=/usr/bin/ed` <br>
`export EDITOR` <br>
or <br>
`# .bashrc` <br>
`export EDITOR=/usr/bin/nano` <br>
or <br>
`export VISUAL="/usr/bin/vim"` <br>
`export EDITOR="$VISUAL"`