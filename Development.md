# Development

This page contains instructions how to build, set up and run Cybervision locally.

## Prepare environment

Create a virtual environment

```shell
python3 -m venv .venv
```

Switch to virtual environment (not required when running from Visual Studio Code)

```shell
. .venv/bin/activate
```

## Build C sources

Build and install sources

```shell
python3 setup.py develop
```

or

```shell
pip3 install -e .
```

## Prepare for distribution

Freeze dependencies:

```shell
pip3 freeze | grep -v cybervision > requirements.txt
```

Install frozen dependencies:

```shell
pip3 install -r requirements.txt
```

Build wheel:

```shell
python3 setup.py bdist_wheel
```

## Installation

```shell
pip install cybervision-<version>.whl
```

# How to run it

```shell
python3 -m cybervision <file1> <file2>
```
