# Run ScanAPI Locally

## Install

### Requirements:
- [Python 3][python]
- [Poetry][poetry]

Clone the repository and enter into the project's folder:

```shell
$ git clone git@github.com:scanapi/scanapi.git
$ cd scanapi
```

Create a [virtualenv][virtualenv] for ScanAPI and activate it:

```shell
$ make sh
```

Install the dependencies:

```shell
$ make install
```

## Run

Run the ScanAPI:

```shell
$ poetry run scanapi
```

For help, run:

```shell
$ poetry run scanapi --help
```

As you may noticed, you need an API specification file to run ScanAPI properly.
Otherwise you will receive this error:

```shell
$ poetry run scanapi
ERROR:scanapi:Could not find API spec file: scanapi.yaml. [Errno 2] No such file or directory: 'scanapi.yaml'
```

For that, we have the [ScanAPI Examples][scanapi-examples] repository, with some API specification
examples that you can use.

### Clone ScanAPI Examples

In another terminal tab, outside `scanapi` folder, clone the [ScanAPI examples][scanapi-examples] project:

```shell
$ git clone git@github.com:scanapi/examples.git
```

Your workspace should have these both folders now:

```shell
▶ ls
scanapi               examples
```

Activate the virtualenv created before:

```shell
$ cd scanapi
$ make sh
```

Run the ScanAPI for the API example you prefer:

**PokèAPI**

```shell
$ poetry run scanapi ../examples/pokeapi/scanapi.yaml -c ../examples/pokeapi/.scanapi.yaml -o ../examples/pokeapi/scanapi-report.html
```

**Demo-API**

```shell
$ source ../examples/demo-api/.env
$ poetry run scanapi ../examples/demo-api/api.yaml -c ../examples/demo-api/.scanapi.yaml -o ../examples/demo-api/scanapi-report.html
```

## Tests

To run the tests, run:

```shell
$ make test
```

For testing, we use [pytest](https://docs.pytest.org/en/stable/). We also use classes to give some
context to the tests, something inspired in [BDD](https://www.departmentofproduct.com/blog/writing-bdd-test-scenarios/):

```python
class TestFileName: # example: TestRegistration
   class TestFunctionName: # example TestRegisterAccount
      class TestContext: # example TestWhenDataIsIncomplete
         def test_expect_behavior(self): # example test_should_return_422
            pass
```

# Add new dependencies

For adding new dependencies, we use Poetry. You can check the official documentation: [https://python-poetry.org/docs/basic-usage/#specifying-dependencies](https://python-poetry.org/docs/basic-usage/#specifying-dependencies)