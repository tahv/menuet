---
icon: lucide/file-cog
---

# Menu Configuration

A menuet configuration is composed of a dict of
`#!py3 { "action": [], "menu": [] }`.
The configuration must be loaded to a [`Model`][menuet.Model] via one of the
following functions:

- [`menuet.loads`][menuet.loads] : takes a `str` document.
- [`menuet.load`][menuet.load] : takes a `bytes` stream document.
- [`menuet.deserialize`][menuet.deserialize] : takes a `dict`.

By default, the [`loads`][menuet.loads]
and [`load`][menuet.load] functions expect a TOML document,
but both functions accept a `parser` argument to parse other file formats such
as JSON or YAML.

//// tab | TOML

```python { .copy }
--8<-- "docs/assets/config_toml.py"
```

/// html | div.result

```text
Example
├── My App
│   ├── Separator ───
│   └── Sub-Menu
│       └── Open GUI
└── Print Hello
```

///

////

//// tab | JSON

```python { .copy }
--8<-- "docs/assets/config_json.py"
```

/// html | div.result

```text
Example
├── My App
│   ├── Separator ───
│   └── Sub-Menu
│       └── Open GUI
└── Print Hello
```

///

////

//// tab | YAML

/// warning

The `pyyaml` package is required.

```console { .copy }
pip install pyyaml
```

///

```python { .copy }
--8<-- "docs/assets/config_yaml.py"
```

/// html | div.result

```text
Example
├── My App
│   ├── Separator ───
│   └── Sub-Menu
│       └── Open GUI
└── Print Hello
```

///

////

//// tab | Python dict

```python { .copy }
--8<-- "docs/assets/config_python.py"
```

/// html | div.result

```text
Example
├── My App
│   ├── Separator ───
│   └── Sub-Menu
│       └── Open GUI
└── Print Hello
```

///

////

//// tab | Python code

```python { .copy }
--8<-- "docs/assets/config_python_code.py"
```

/// html | div.result

```text
Example
├── My App
│   ├── Separator ───
│   └── Sub-Menu
│       └── Open GUI
└── Print Hello
```

///

////

## Action Options

The `[[action]]` tables accepts the following options:

```toml { .copy }
[[action]]                   # `action` is an array of action tables
id = "my-action"             # unique identifier [required]
label = "My Action"          # display name
menu = ["Menu", "Sub-Menu"]  # menus hierarchy leading to this action
group = "My Group"           # groups related menus and actions together
cb = "print('Hello !')"      # action callback
desc = "Print Hello"         # tooltip
icon = "icons/my-icon.png"   # action icon
extra = {}                   # extra user data
```

## Menu Options

The `[[menu]]` tables accepts the following options:

```toml { .copy }
[[menu]]                    # `menu` is an array of menu tables
label = "My Menu"           # display name [required]
desc = "My App Scripts"     # tooltip
menu = ["Parent Menu"]      # menus hierarchy leading to this menu
group = "My Group"          # groups related menus and actions together
icon = "icons/my-icon.png"  # menu icon
extra = {}                  # extra user data
```

Menus defined in `[[action]]` tables are created automatically.
Declare a `[[menu]]` explicitly to configure its `icon`, `group` or `desc`.

## `icon` Schemes

The `icon` option accepts a value in the format `<path>` or `<scheme>:<value>`.
The following schemes are available:

- `path` *(default)*: takes a path to an icon file.
  [Relative icons paths](./recipes.md#resolve-relative-icons-paths)
  are resolved when loading the menu to a model.

    ```toml
    icon = "icons/settings.png"
    ```

    ```toml
    icon = "path:icons/settings.png"
    ```

- `res`: load a [resource file][importlib.resources.files].
  Value is in the form `res:importable.module:file.ext`.

    ```toml
    icon = "res:myapp.data:logo.svg"
    ```

## `cb` Schemes

The `cb` option accepts a value in the format `<script>` or `<scheme>:<value>`.
The following schemes are available:

- `exec` *(default)*: takes a Python script.

    ```toml
    cb = "print('Hello !')"
    ```

    ```toml
    cb = "exec:import myapp; myapp.open_gui()"
    ```

    ```toml
    cb = """\
    from importlib.metadata import version
    print(version("myapp"))
    """
    ```

    ```toml
    cb = """exec:\
    import myapp
    myapp.open_gui()
    """
    ```

- `ep`: loads an [entry point][importlib.metadata.EntryPoint].
  Value is in the form `ep:importable.module:callable`.

    ```toml
    cb = "ep:myapp.my_module:open_gui"
    ```

    ```toml
    cb = "ep:myapp:my_function"
    ```

- `copy`: copy its value to the clipboard.

    ```toml
    cb = "copy:Lorem ipsum dolor sit amet"
    ```

    /// warning

    The `copy` scheme requires the
    [copykitten](https://pypi.org/project/copykitten/) package,
    which is available as an extra:

    ```console { .copy }
    pip install menuet[copy]
    ```

    ///

- `url`: takes a URL and open it in the default browser.

    ```toml
    cb = "url:https://tahv.gitlab.io/menuet"
    ```

## JSON Schema

Menuet provides its own
[JSON Schema](https://json-schema.org/understanding-json-schema/about).
If your editor supports TOML schema validation,
it's recommended to set it up to enable validation diagnostics and auto-complete
when editing a menu file:

Both [tombi](https://tombi-toml.github.io/tombi/docs)
and [taplo](https://taplo.tamasfe.dev/) supports the `#:schema` directive to
specify the schema to use for the document.

Add the comment directive at the beginning of the document,
followed by a blank line.

```toml { title="menu.toml" .copy }
#:schema https://tahv.gitlab.io/menuet/menuet.json

```

### Sub Schema

[tombi](https://tombi-toml.github.io/tombi/docs) can be configured with
[sub schema](https://tombi-toml.github.io/tombi/docs/configuration#sub-schema)
to apply a schema to a specific part of the TOML document.

```toml { title="tombi.toml" .copy }
[[schemas]]
root = "tool.my-menu"
path = "https://tahv.gitlab.io/menuet/menuet.json"
include = ["pyproject.toml"]
```

## Builders Features

{{ read_yaml('assets/builder-features.yaml') }}

:lucide-check:{ .supported-yes } supported,
:lucide-check:{ .supported-partial } partially supported,
:lucide-x:{ .supported-no } not supported
