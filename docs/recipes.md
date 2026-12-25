---
icon: lucide/cooking-pot
---

# Recipes

## Execute actions programmatically

Access any [Action][menuet.Action] in a [Model][menuet.Model] with
[`Model.get_action`][menuet.Model.get_action].

```python { .copy }
import menuet

model = menuet.Model()
menuet.deserialize(
    {
        "action": [{
            "id": "hello-world",
            "cb": "print('Hello World !')",
        }],
    },
    model
)

model.get_action("hello-world").cb()
```

/// html | div.result

```text
Hello World
```

///

## Load menu from a `pyproject.toml`

The `root_keys` argument on the [load][menuet.load]
and [loads][menuet.loads] functions lets you define a menu inside a sub-table
such as the `[tool]` table of a `pyproject.toml`.

```toml  { title="pyproject.toml", .copy }
[project]
name = "myapp"
verion = "1.0.0"

[[tool.myapp.my-menu.action]]
id = "hello-world"
label = "Print Hello"
cb = "print('Hello World !')"
```

```python { .copy }
from pathlib import Path

import menuet

model = menuet.Model()
menuet.loads(
    Path("pyproject.toml").read_text(),
    model,
    root_keys=("tool", "myapp", "my-menu"),
)

model.get_action("hello-world").cb()
```

/// html | div.result

```text
Hello World
```

///

## Define multiple menus in the same file

A single file can define multiple independent menus,
each living under its own sub-table.
This recipe use different `root_keys` to load the `foo` or `bar` menus.

```toml { title="menu.toml", .copy }
[[foo.action]]
id = "print-foo"
label = "Print Hello Foo"
menu = ["Foo Menu"]
cb = "print('Hello from foo')"

[[bar.action]]
id = "print-bar"
label = "Print Hello Bar"
menu = ["Bar Menu"]
cb = "print('Hello from bar')"
```

//// tab | Loading **foo** menu

```python { .copy }
from pathlib import Path

import menuet
from menuet.builders.text import TextMenuBuilder

model = menuet.Model()
menuet.loads(Path("menu.toml").read_text(), model, root_keys=("foo",))

print(TextMenuBuilder(model, root_menu="Example").build())
```

/// html | div.result

```text
Example
└── Foo Menu
    └── Print Hello Foo
```

///

////

//// tab | Loading **bar** menu

```python { .copy }
from pathlib import Path

import menuet
from menuet.builders.text import TextMenuBuilder

model = menuet.Model()
menuet.loads(Path("menu.toml").read_text(), model, root_keys=("bar",))

print(TextMenuBuilder(model, root_menu="Example").build())
```

/// html | div.result

```text
Example
└── Bar Menu
    └── Print Hello Bar
```

///

////

## Load multiple files in a Model

It is possible to load multiple files into the same model.

```toml { title="menu.toml", .copy }
[[menu]]
label = "Sub-Menu"
menu = ["My App"]
group = "Separator"

[[action]]
id = "open-gui"
label = "Open GUI"
cb = "import myapp; myapp.open_gui()"
menu = ["My App", "Sub-Menu"]
```

```toml { title="menu-extension.toml", .copy }
[[action]]
id = "print-hello"
label =  "Print Hello"
cb = 'print("Hello")'
```

```python { .copy }
from pathlib import Path

import menuet
from menuet.builders.text import Render, TextMenuBuilder

model = menuet.Model()
menuet.loads(Path("menu.toml").read_text(), model)
menuet.loads(Path("menu-extension.toml").read_text(), model)

print(TextMenuBuilder(model, root_menu="Example", render=Render.UTF8).build())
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

## Resolve relative `icons` paths

By default, `Action.icon` and `Menu.icons` paths
are relative to [os.getcwd][], the process current directory.

The [menuet.load][], [menuet.loads][] and [menuet.deserialize][]
functions accepts a `cwd` argument to resolve icons
relative to the specified directory instead.

```toml { title="resources/menu.toml", hl_lines="5", .copy}
[[action]]
id = "print-hello"
label =  "Print Hello"
cb = 'print("Hello")'
icon = "icon.svg"
```

//// tab | With `cwd`

```python { .copy }
from pathlib import Path

import menuet

file = Path("resources/menu.toml")
model = menuet.Model()
menuet.loads(file.read_text(), model, cwd=file.parent)

print(model.get_action("print-hello").icon)
```

/// html | div.result

```
resources/icon.svg
```

///

////

//// tab | Without `cwd`

```python { .copy }
from pathlib import Path

import menuet

file = Path("resources/menu.toml")
model = menuet.Model()
menuet.loads(file.read_text(), model)

print(model.get_action("print-hello").icon)
```

/// html | div.result

```
icon.svg
```

///

////

## Filter actions added to Model

This recipe shows how filter
which [Action][menuet.Action] get added to the [Model][menuet.Model] based on a
custom `predicate`.
In this case, keeping only actions relevant in Maya.

```toml { title="menu.toml", .copy }
[[action]]
id = "maya-tool"
label = "Maya Tool"
extra.dcc = ["maya"]

[[action]]
id = "max-tool"
label = "3ds Max Tool"
extra.dcc = ["max"]

[[action]]
id = "maya-or-mas-tool"
label = "Maya or 3ds Max Tool"
extra.dcc = ["maya", "max"]

[[action]]
id = "any-dcc-tool"
label = "DCC Agnostic Tool"
```

```python { .copy }
from pathlib import Path

import menuet
from menuet.builders.text import Render, TextMenuBuilder


def filter_maya_actions(action: menuet.Action) -> bool:
    dccs = action.extra.get("dcc", None)
    return not isinstance(dccs, list) or ("maya" in dccs)


model = menuet.Model()
menuet.loads(
    Path("menu.toml").read_text(),
    model,
    predicate=filter_maya_actions,
)

print(TextMenuBuilder(model, root_menu="Example", render=Render.UTF8).build())
```

/// html | div.result

```text
Example
├── DCC Agnostic Tool
├── Maya or 3ds Max Tool
└── Maya Tool
```

///

## Entry Points Plugin Framework

In this example, the `myapp` packages build a menu that's populated by plugins,
discovered through
[entry points](https://packaging.python.org/en/latest/specifications/entry-points/).
The `main` function initialize the [Model][menuet.Model]
and lookup the `myapp.menu` entry point group to discover its
[Actions][menuet.Action].

```python { title="myapp/__main__.py" hl_lines="16 28" .copy }
from __future__ import annotations

import logging
from importlib.metadata import entry_points

from PySide6 import QtWidgets

import menuet
from menuet.builders.qt import QMenuBuilder

logger = logging.getLogger("myapp")


def main() -> None:
    model = menuet.Model()
    _load_entry_points(model, "myapp.menu")

    app = QtWidgets.QApplication([])

    window = QtWidgets.QMainWindow()
    builder = QMenuBuilder(model, root_menu="My App")
    window.menuBar().addMenu(builder.build())
    window.show()

    app.exec()


def _load_entry_points(model: menuet.Model, group: str) -> None:
    for ep in entry_points(group=group):
        try:
            func = ep.load()
        except Exception:
            logger.exception("Failed to load %r", ep)
            continue

        try:
            actions = func()
        except Exception:
            logger.exception("Failed to call %r", ep)
            continue

        if not isinstance(actions, list):
            logger.error("Expected 'list', found %s: %s", type(actions), ep)
            continue

        for item in actions:
            if isinstance(item, menuet.Menu):
                model.add_menu(item)
            elif isinstance(item, menuet.Action):
                model.add_action(item)
            else:
                logger.error(
                    "Expected %r item to be a 'bolero.Action' or 'bolero.Menu' type, "
                    "got %r that is a %r",
                    ep,
                    item,
                    type(item).__name__,
                )


if __name__ == "__main__":
    main()
```

The plugin `myplugin` make its actions available to `myapp` by defining it an
`myapp.menu` entry point in its `pyproject.toml` (and/or `setup.cfg`,
`setup.py`) file.

/// tab | pyproject.toml

```toml { .copy }
[project.entry-points."myapp.menu"]
myplugin = "myplugin.actions:actions"
```

///

/// tab | setup.cfg

```ini { .copy }
[options.entry_points]
myapp.menu =
    myplugin = myplugin.actions:actions
```

///

/// tab | setup.py

```python { .copy }
from setuptools import setup

setup(
    entry_points={
        'myapp.menu': [
            'myplugin = myplugin.actions:actions',
        ]
    }
)
```

///

/// tab | entry_points.txt
```ini
[myapp.menu]
myplugin = myplugin.actions:actions
```
///

The `actions` hook function returns a list of [Actions][menuet.Action]
and [Menus][menuet.Menu] to add to `myapp` menu.

```python { title="myplugin/actions.py" hl_lines="3" .copy }
import menuet

def actions() -> list[menuet.Menu | menuet.Action]:
    return [
        menuet.Action(
            id="hello-world",
            label="Hello World",
            cb="print('Hello World !')",
        ),
        menuet.Action(
            id="open-gui",
            label="Open GUI",
            menu=("Sub Menu",),
            cb=open_dialog,
        ),
    ]

def open_dialog() -> None:
    from PySide6 import QtWidgets

    QtWidgets.QMessageBox.information(None, "Demo", "Example Dialog")
```

## Qt Rich Tooltip

Qt tooltips supports [Rich Text](https://doc.qt.io/qt-6/richtext.html) with a
[limited HTML Subset](https://doc.qt.io/qt-6/richtext-html-subset.html).

//// tab | Rich Tooltip

```python { hl_lines="13" .copy }
from textwrap import dedent
from PySide6 import QtWidgets
import menuet
from menuet.builders.qt import QMenuBuilder

model = menuet.Model()
menuet.loads(
    dedent("""\
    [[action]]
    id = "print-hello"
    label =  "Print Hello"
    cb = 'print("Hello")'
    desc = "Print <b>Hello</b> to the <i>console</i>"
    """),
    model,
)

app = QtWidgets.QApplication([])

menu = QMenuBuilder(model, root_menu="Demo").build()
window = QtWidgets.QMainWindow()
window.menuBar().addMenu(menu)
window.show()

app.exec()
```

/// html | div.result

![Qt Rich Tooltip](./assets/qt-rich-tooltip.png)

///

////

//// tab | Tooltip Formatter

[QMenuBuilder][menuet.builders.qt.QMenuBuilder] accept a `tooltip` argument to
further customize the tooltip.

```python { hl_lines="11-20 30 37" .copy }
from textwrap import dedent

from PySide6 import QtWidgets
from PySide6.QtCore import Qt

import menuet
from menuet import Action
from menuet.builders.qt import QMenuBuilder


def tooltip(action: Action) -> str:
    """Format `action` tooltip."""
    text = ""
    if action.label:
        text += f"<h2>{action.label}</h2>\n"
    text += f"<b>id:</b> <code>{action.id}</code>\n"
    if action.desc:
        text += "<h3>Description</h3>\n"
        text += "<p>{}</p>\n".format(action.desc.replace("\n", "<br>"))
    return text


model = menuet.Model()
menuet.loads(
    dedent("""\
    [[action]]
    id = "print-hello"
    label =  "Print Hello"
    cb = 'print("Hello")'
    desc = "Print <b>Hello</b> to the <i>console</i>"
    """),
    model,
)

app = QtWidgets.QApplication([])

menu = QMenuBuilder(model, root_menu="Demo", tooltip=tooltip).build()
window = QtWidgets.QMainWindow()
window.menuBar().addMenu(menu)
window.show()

app.exec()
```

/// html | div.result

![Formatted Qt Tooltip](./assets/qt-format-tooltip.png)

///

////

## Creating a custom menu builder

If your application is not supported,
`menuet` provides all the tools necessary to create your own menu builder.

/// tip | Please, consider opening a [merge request](https://gitlab.com/tahv/menuet/-/merge_requests) to share your builder !

///

With [Model.iter][menuet.Model.iter],
iterate over the [ItemGroup][menuet.ItemGroup],
[ItemMenu][menuet.ItemMenu] and [ItemAction][menuet.ItemAction] of your model.
Build and parent them via the API of your application.
The build function should generally follow this structure:

```python
from typing import Any, TypeAlias

import menuet

MenuType: TypeAlias = Any


def example_builder(model: menuet.Model, root: MenuType) -> None:
    menus: dict[tuple[str, ...], MenuType] = {(): root}

    for item in model.iter(recursive=True):
        parent = menus[item.menu]

        if isinstance(item, menuet.ItemGroup):
            # Build the separator
            ...

        elif isinstance(item, menuet.ItemMenu):
            # Build the menu and add it to `menus`
            menu = ...
            menus[item.path] = menu

        elif isinstance(item, menuet.ItemAction):
            # Build the action
            ...

        else:
            raise TypeError(item)
```

You will find plenty of examples in the
[menuet/builders](https://gitlab.com/tahv/menuet/-/tree/main/src/menuet/builders?ref_type=heads)
directory.
