## Custom Template Integration
Generate now has integrated support for custom templates when installed via `Makefile`. (https://github.com/membersincewayback/gen/wiki/Installation)
`Makefile` will create a template directory in your home directory (`/home/<username>/.gen/templates`) and `gen` will automatically detect it's existence.

To utilize custom templates you simply need to create a file named "`template`" with an extension recognized by `gen` (example: `template.sh`) and gen will automatically detect and use your custom template.
  * Any input inside a custom template file will automatically be echoed to a new file generated with a matching extension.
    * **NOTE**: Currently, only file extensions recognized be `gen` may be used, however the goal moving forward will be auto-detection of custom file extensions.
  * Look for an upcoming feature to use "`-d`" to use a default template regardless of the existence of a custom template.

**NOTE**: Use of custom templates is optional. If you wish, you may `rm -rf .gen/templates` without affecting the functionality of `gen`.
