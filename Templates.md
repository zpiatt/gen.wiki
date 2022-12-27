## Default Templates
Generate will input templates for several common languages by default. These include: 
- `Python`
- `JavaScript`
- `HTML` 
- `Perl`
- `C`
- `sh`, `Bash`, `Zsh`, `Csh`, `Ksh`, etc. 

## Custom Template Integration
Generate has integrated support for custom templates when installed via `Makefile` (https://github.com/membersincewayback/gen/wiki/Installation).
`Makefile` will create a template directory in your home directory (`/home/<username>/.gen/templates`) and `gen` will automatically detect it's existence.

To utilize custom templates create a file named "`template`" in the `.gen/templates` directory with any extension (example: `gen ~/.gen/templates/template.example`), input custom template text, and `gen` will automatically use this custom template when generating a file with a matching extension. (`gen test.example`).
  * Any input inside a custom template file will automatically be echoed to a new file generated with a matching extension.
  * When selected, the `-d` option will use default gen template regardless of the existence of a custom template.
  * When selected, the `-x` option will make a file created with `gen` executable regardless of whether it would have done so by default.

**NOTE**: Use of custom templates is optional. If you wish, you may `rm -rf .gen/templates` without affecting the functionality of `gen`.
