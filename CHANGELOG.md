# Changelog

[Semantic Versioning](https://semver.org/)

## [4.1.6] - 2026-12-23

- Type checkers accept `weather()` without a `language` again, as in `wttr.weather("Paris")`, and see the English model it returns.

## [4.1.5] - 2026-11-15

- Declare typing-extensions as a dependency on Python before 3.13, where pywttr takes `TypeVar` from it. It used to come only through pydantic.

## [4.1.4] - 2026-11-15

- Require pydantic 2.5 or newer. 4.1.3 asked for 2.10, more than pywttr needs. Before 2.5, `pywttr.Wttr()` fails with `AttributeError`, because `validate_call` can't wrap `__init__` of a class with `__slots__`.

## [4.1.3] - 2026-11-15

- Require pydantic 2.10 or newer. Older versions don't work: with 2.0 pywttr doesn't import, from 2.4 to 2.7.1 the response models don't load once typing-extensions 4.12 or newer is installed, and up to 2.9 a validation error of `Wttr.weather` is titled "weather" instead of "Wttr.weather".
- Describe the package on PyPI as a typed Python client for the wttr.in weather API, with keywords, classifiers and links to the changelog and the issue tracker.

## [4.1.1] - 2026-11-07

- Load only the models of the language a request asks for, not those of all 76, which takes roughly 400 ms off `import pywttr`. pywttr-models 2.1.1, now required, imports each language's models the first time they are used, and `Wttr.weather` no longer has pydantic evaluate its return type, `pywttr_models.AnyModel`, on import.

## [4.1.0] - 2026-11-04

- Support all 76 languages wttr.in has. pywttr-models 2.1.0, now required, adds the 41 that were missing, such as `Language.ES` (Spanish), `Language.JA` (Japanese) and `Language.PT` (Portuguese). wttr.in translates most of them only in part, and gives untranslated descriptions in English. Each one has a `weather()` overload, so type checkers know its model.

## [4.0.6] - 2026-11-03

- With the default base URL, requests go to `https://wttr.in/<location>` again instead of `https://wttr.in//<location>`, which wttr.in answered with a redirect. A session that doesn't follow redirects, such as a plain `httpx2.Client()`, works again.
- Declare pydantic as a dependency, since pywttr imports it directly, and require httpx2 2.0.0 or newer.

## [4.0.5] - 2026-10-15

- New documentation at <https://monosans.github.io/pywttr>: a guide with an example for each task and an API reference that describes every response field with its unit.
- Shorter docstrings that describe every argument, the error raised for an unknown location, and that `close()` also closes a session you passed.

## [4.0.4] - 2026-10-15

- Upload [PEP 740](https://peps.python.org/pep-0740/) attestations to PyPI, so you can verify that the distributions were published from the GitHub Actions workflow of this repository.

## [4.0.3] - 2026-10-14

- Drop support for Python 3.10.
- Don't require typing-extensions.

## [4.0.2] - 2026-06-08

- Drop support for Python 3.9.
- Migrate from unmaintained httpx to httpx2.
- Migrate docs to GitHub Pages.

## [4.0.1] - 2025-10-09

- Improve JSON parsing performance.

## [4.0.0] - 2024-12-12

- Switch from `requests` to `httpx`.

## [3.0.0] - 2024-12-08

- New context manager based API focusing on correct and performant HTTP session management.
- Switch to Pydantic v2. This also improves performance.
- Previously all model fields were strings, now some are int or float.

## [2.3.0] - 2023-09-05

- Raise the minimum required version of Python from 3.7 to 3.8.
- Add a new more flexible and simpler API consisting of `pywttr.get_weather` function and `pywttr.Language` enum. The old `pywttr.Wttr` API still works, but is marked deprecated.

## [2.2.2] - 2023-07-08

- Lower minimum required Python version from 3.7.2 to 3.7.

## [2.2.1] - 2023-07-06

- Add documentation.

## [2.2.0] - 2023-04-22

- Reexport models from pywttr-models.

## [2.1.0] - 2022-11-26

- Add support for Galician language.

## [2.0.2] - 2022-11-26

- Allow keyword-only arguments of public methods to be positional.

## [2.0.1] - 2022-08-15

- Raise minimum required Python version from 3.7 to 3.7.2.
- Add docstring to `__init__.py`.
- Add `from __future__ import annotations` to all modules.
- Use relative imports.

## [2.0.0] - 2022-06-13

- Remove unsupported languages.

## [1.0.2] - 2022-06-03

- Drop Python 3.6 support.
- Update dependencies.

## [1.0.1] - 2022-04-16

- Use `__slots__`.

## [1.0.0] - 2022-02-21

- Rewrite everything.

## [0.1.3] - 2022-01-26

- Use `parse_obj` method for models.
- Check `if isinstance(session, requests.Session)`.

## [0.1.2] - 2022-01-02

- Raise `HTTPError` if 400 <= status_code < 600.

## [0.1.1] - 2021-12-12

- Initial release.
