# typed-config

[![PyPI version](https://img.shields.io/pypi/v/trysac-typed-config)](https://pypi.org/project/trysac-typed-config/)
[![License: MIT](https://img.shields.io/pypi/l/trysac-typed-config)](LICENSE)
[![CI](https://github.com/Trysac/u056-typed-config/actions/workflows/ci.yml/badge.svg)](https://github.com/Trysac/u056-typed-config/actions/workflows/ci.yml)

Typed configuration from environment, .env and JSON files into frozen dataclasses, with aggregated errors, masked secrets and generated docs

## Problem

Services read settings from environment variables and `.env` or JSON files, and the usual code is a
scatter of `os.environ.get` calls with hand-written casts. A missing or malformed value then fails
late, one error at a time, and the list of variables in the docs drifts from what the code reads.
This package loads a dataclass schema from defaults, files and an environment mapping in that order
of precedence, converts each value to the annotated type, wraps secrets so they do not appear in
`repr` and reports every problem at once in one `ConfigError`. The same schema renders a Markdown
table and an example `.env` file. It supports scalars (`str`, `int`, `float`, `bool`, `Path`,
`Secret`, enums), lists, optionals and nested dataclasses only; it does not watch files or reload.

## Install

```sh
pip install trysac-typed-config
# or
uv add trysac-typed-config
```

Requires Python 3.10 or newer. No runtime dependencies.

## Usage

```python
from dataclasses import dataclass, field

from typed_config import ConfigError, Secret, load, render_env_example


@dataclass
class Database:
    host: str = "localhost"
    port: int = 5432
    password: Secret = field(default=Secret(""), metadata={"doc": "Database password"})


@dataclass
class Settings:
    debug: bool = False
    db: Database = field(default_factory=Database)


env = {"APP_DEBUG": "true", "APP_DB__PORT": "6543", "APP_DB__PASSWORD": "s3cret"}
settings = load(Settings, env=env, prefix="APP_")
print(f"debug={settings.debug},port={settings.db.port}")  # debug=True,port=6543
print(repr(settings.db.password))  # Secret('***')
print(settings.db.password.reveal())  # s3cret

try:
    load(Settings, env={"APP_DEBUG": "maybe", "APP_DB__PORT": "high"}, prefix="APP_")
except ConfigError as exc:
    problems = [f"{e.path}:{e.code}" for e in exc.errors]
    print(",".join(problems))  # db.port:invalid_type,debug:invalid_type

print(render_env_example(Settings, prefix="APP_").splitlines()[-1])  # APP_DB__PASSWORD=
```

## Documentation

- [Architecture](docs/ARCHITECTURE.md) and [decisions](docs/decisions/)
- [Testing](docs/TESTING.md) and [security](docs/SECURITY.md)
- [Project record](docs/PROJECT.md) and [stack](docs/STACK.md)
- [Changelog](CHANGELOG.md) and [contributing guide](CONTRIBUTING.md)

## License

[MIT](LICENSE) (c) 2026 Miguel Gomez
