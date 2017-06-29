## SanitizeFieldsForm

(Preliminary; this is part of PR [#1395](https://github.com/Cadasta/cadasta-platform/pull/1395/files), which has not been merged yet).

`core.form_mixins.SanitizeFieldsForm` must be added to all forms that accept user input. It makes sure all fields are sanitized (HTML tags and emojis removed; strings cannot start with `+`, `-`, `@` or `=`. 
