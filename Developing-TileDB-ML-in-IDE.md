# Developing TileDB-ML in IDE

TileDB-ML has been developed mainly on [PyCharm](https://www.jetbrains.com/pycharm/). PyCharm is an IDE for Python Development.

After cloning the project to your local filesystem, you can import the project in Pycharm.

## Build
Be sure to create your own virtual environment to install the dependencies of the project.

### Install the virtualenv package

* You should first install the `virtualenv` package from `pip` registry.
```
pip install virtualenv
```

### Create the virtual environment
To create a virtual environment, you must specify a path. For example to create one type the following:

```python3 -m [venv_name] /path/to/new/virtual/environment```

Be sure that virtual environment created has `python3` as the designated python interpreter.

### Activate environment

You can activate the python environment by running the following command:

```
source /path/to/new/virtual/environment/bin/activate
```

### Install TileDB-ML requirements
To install the dependencies of the repo follow the instructions on the [README.md](https://github.com/TileDB-Inc/TileDB-ML#readme) file

### Deactivate the virtual environment
To deactivate the virtual environment and use your original Python environment, simply type:

```
deactivate
```

## Running Tests

Tests of TileDB-ML run with `pytest` library. If you install the `[full]` configuration of TileDB-ML `pytest` is included by default. You can run the tests on PyCharm's terminal or you can create a `Run/Debug Configuration`. For the latter you can follow the steps described in [PyCharm::Pytest](https://www.jetbrains.com/help/pycharm/pytest.html)