NLTK is in maintenance mode. We welcome bugfixes and improvements to documentation.
We can accommodate new functionality where there is a member of the [NLTK Team](https://www.nltk.org/team.html) to shepherd through the changes.

As always, the following expectations apply to project members and pull requests will be vetted accordingly:

* present suggestions for new functionality first in the [issue tracker](https://github.com/nltk/nltk/issues) and seek support from community members, plus a sponsor from the [NLTK Team](https://www.nltk.org/team.html).
* assign copyright of the code to the "NLTK Project" (authors are identified at the top of each module)
* ensure that code works with the latest NLTK-supported version of Python
* maintain high-quality coding standards; follow [PEP-8 Style](http://www.python.org/dev/peps/pep-0008/) for code; use new style classes
* document method parameters using [Sphinx markup](http://sphinx-doc.org/domains.html#python-signatures)
* include doctests in the module, class, and method docstrings following the model of the `nltk.tokenize` package
* test the module docstrings and `.../nltk/test/*.doctest` when code is changed
* follow the guidelines on [[Package Structure]]
* include detailed commit messages
* ensure that changes don't break other code (or else update other code as needed)
