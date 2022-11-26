A quick note about editors:

    {EDITOR:-vi} is designed to check if a user has set the environmental variable: "$EDITOR". If unset, it will default to Vi, which in many cases is logically linked to VIM. Selecting "-e" will assign "$EDITOR" to the editor you input (nano, emacs, etc) for the duration of the script. After execution your environmental variable will remain unchanged.
