This page explains how to build a development environment.

# Python
## prerequisites
The following commands are available.

- pip
- pyenv(https://github.com/pyenv/pyenv#installation)

## python
- Install python at a specific version.

```shell
pyenv install <version>
```

## pipenv
- Install `pipenv` with `pip`.

```shell
pip install pipenv
```

- Set up a virtual environment.

```shell
pipenv install --python <version>
```

While building the environment, pipenv automatically installs the required packages and dependencies, which are specified in `Pipfile` and `Pipfile.lock` files.

- Add a package.

```shell
pipenv install <package>
```

