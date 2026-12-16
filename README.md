# @wocker/mongodb-plugin

###### Docker workspace for web projects

[![npm version](https://img.shields.io/npm/v/@wocker/mongodb-plugin.svg)](https://www.npmjs.com/package/@wocker/mongodb-plugin)
[![Publish](https://github.com/kearisp/wocker-mongodb-plugin/actions/workflows/publish-latest.yml/badge.svg?event=release)](https://github.com/kearisp/wocker-mongodb-plugin/actions/workflows/publish-latest.yml)
[![License](https://img.shields.io/npm/l/@wocker/mongodb-plugin)](https://github.com/kearisp/wocker-mongodb-plugin/blob/master/LICENSE)

[![npm total downloads](https://img.shields.io/npm/dt/@wocker/mongodb-plugin.svg)](https://www.npmjs.com/package/@wocker/mongodb-plugin)

> ⚠️ **This plugin is deprecated.** It is replaced by the [db plugin](https://www.npmjs.com/package/@wocker/db-plugin) (provider `mongodb`). It still works, but it gets no new features or fixes.
>
> To migrate your MongoDB services:
>
> ```shell
> ws plugin:install db
> ws db:migrate --provider mongodb
> ws plugin:remove mongodb
> ```
>
> The migration copies only the configs: the containers and the data stay where they are and are shared with the db plugin. After it, don't run `ws mongodb:destroy` — it removes the data the migrated instance uses.
>
> If you don't need the db plugin, run `ws mongodb:destroy <name>` for each MongoDB service before `ws plugin:remove mongodb`: removing the plugin leaves the containers and the data in place.

## Installation

**Note:** It is recommended to install Wocker globally to ensure accessibility from any directory in your terminal.

```shell
npm i -g @wocker/ws
```

```shell
ws plugin:install mongodb
```


### Completion

Wocker comes with shell completion support to enhance your development workflow. To enable shell completion, run the following command:

```bash
source <(ws completion script)
```

This will enable tab completion for `ws` commands, providing a more convenient and efficient way to interact with the tool.


## Documentation

Wocker is a powerful tool for managing your web project's Docker workspace. It provides a convenient and efficient way to set up and manage your Docker containers.

For more information and detailed usage, please refer to the [documentation](https://kearisp.github.io/wocker).
