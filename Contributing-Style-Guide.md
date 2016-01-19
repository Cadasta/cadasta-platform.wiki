## Python

### General rules

We write Python3.

We follow [PEP8 conventions](https://www.python.org/dev/peps/pep-0008/) throughout all our Python code. Key principles include:

- Always use spaces for indentation. Four spaces make one tab. 
- Maximum line length is 79 characters. 
- Always encode source files in UTF-8.

#### Imports

Try to keep your imports small and only import those definitions of a module that you actually need in your script. 

```python
from django.views.generic import CreateView, TemplateView
```

If you, however, need many definitions from a single module it's more readable to import the module and call the definitions from the module.

Don't do:

```python
from django.views.generic import (CreateView, TemplateView, ListView,
    UpdateView, DeleteView)
```

Do this instead:

```python
from django.views import generic as generic_views

(...)

generic_views.CreateView(...)
```

Never import `*` from a module. This can significantly affect performance and might have other unwanted consequences. 

Don't do this, ever:

```python
from django.views import *
```

#### A few words on strings

Use single quotes for symbol-like strings and double quotes for natural language messages:

```python
MESSAGES = {
    'English': "This organisation has no members.",
    'German':  "Diese Organisation hat keine Mitglieder."
}
```

Use triple-double quotes for doc strings:

```python
def get_members(self):
    """Returns all members"""
    return self.members
```

Make interpolated strings readable:

```python
"{org_name} has {num_members} members.".format(
    org_name="Habitat for Humanity",
    num_members=10
)
```

Never use string concatenation—it makes internationalisation impossible.

### Text editors

Use the IDE or text editor you personally prefer.

The repository contains an [EditorConfig](http://editorconfig.org/) file, which helps developers maintain consistent coding styles between different editors and IDEs. EditorConfig plugins are available for most editors:

- [Emacs](https://github.com/editorconfig/editorconfig-emacs)
- [vim](https://github.com/editorconfig/editorconfig-vim)
- [SublimeText](https://github.com/sindresorhus/editorconfig-sublime)
- [Atom](https://github.com/sindresorhus/atom-editorconfig)

Lint your code using [Flake8](https://pypi.python.org/pypi/flake8) for potential errors before committing. Flake8 provider are available for several text editors: 

- Vim: [vim-flake8](https://github.com/nvie/vim-flake8)
- Sublime Text: [SublimeLinter-flake8](https://github.com/SublimeLinter/SublimeLinter-flake8) (requires [SublimeLinter](http://www.sublimelinter.com/en/latest/))
- Atom: [linter-flake8](https://atom.io/packages/linter-flake8) (requires [linter](https://atom.io/packages/linter))
- Emacs: Flake8 [works with flymake](http://www.emacswiki.org/emacs/PythonProgrammingInEmacs).


## Javascript

Airbnb has pulled together comprehensive [ES6](https://github.com/airbnb/javascript) and [React](https://github.com/airbnb/javascript/tree/master/react) guides that we follow for everything JavaScript. 

Use ESLint to lint your JS code:

- Airbnb has a [ESLint config](https://github.com/airbnb/javascript/tree/master/packages/eslint-config-airbnb) companioning the style guide.
- Learn how to setup [ESLint with Sublime Text](http://jonathancreamer.com/setup-eslint-with-es6-in-sublime-text/)