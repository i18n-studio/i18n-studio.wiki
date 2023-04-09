# General

To create your own configuration, you must first create a "18n.config.json" at the root level (node_modules level) of the project.

## Options

Currently the following configuration options are available:

| Option  | Description                                       | Values                     |
|---------|---------------------------------------------------|----------------------------|
| dir     | Directory, where the translation files are.       | string                     |
| pattern | A pattern for the files which should be included. | RegExp (default:" _.json_")|
