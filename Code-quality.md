# Code quality

The main focus of this project is code quality. Here is how it is enforced :

## Unit tests

The production code is tested using [phpunit](https://github.com/sebastianbergmann/phpunit).

[![tests](https://github.com/IngeniozIT/psr-container-edict/actions/workflows/1-tests.yml/badge.svg)](https://github.com/IngeniozIT/psr-container-edict/actions/workflows/1-tests.yml)

### Code coverage

Using [TDD](https://en.wikipedia.org/wiki/Test-driven_development) to design the system through the use of tests allows this project to have **100% code coverage**.

[![Code Coverage](https://codecov.io/gh/IngeniozIT/psr-container-edict/branch/master/graph/badge.svg)](https://codecov.io/gh/IngeniozIT/psr-container-edict)

### Mutation testing

To ensure the quality of the unit tests, we use mutation testing with [infection](https://github.com/infection/infection).

## Production code

To make sure the production code quality remains as high as possible, several tools are used :

* [phan](https://github.com/phan/phan) (with no issues suppressed)
* [phpcs](https://github.com/squizlabs/PHP_CodeSniffer) (using the [PSR-12 standard](https://www.php-fig.org/psr/psr-12/))
* [psalm](https://github.com/vimeo/psalm) (with the strictest error level possible)
* [phpstan](https://github.com/phpstan/phpstan) (with the strictest error level possible)

[![code-quality](https://github.com/IngeniozIT/psr-container-edict/actions/workflows/2-code-quality.yml/badge.svg)](https://github.com/IngeniozIT/psr-container-edict/actions/workflows/2-code-quality.yml)