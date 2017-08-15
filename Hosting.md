# Current Situation

Currently the training docs are hosted on [T.P.O](https://training.plone.org) and on [RTD](https://readthedocs.org/).

## Setup

### T.P.O

With a commit to master, travis will run some basic checks (Spell-check, Link-check, Test-build of Sphinx).
If these tests succeed, travis will upload then the HTML to T.P.O.

Because of the way how travis works, this is of course **not working with forks**, it *only* works with branches.
This is also not a bug, this is OK, otherwise there would serious something wrong with travis !

I am writing this because people were 'complaining' about this and that they are getting a failing travis from within
their fork....

### RTD

RTD is connected with a webhook to the docs repository, that means if you commit/merge this webhook is called and pushing to RTD.

## Future

Still a interesting challenge !

The new repository structure will **not work** with RTD out of the box, the questions here is what are the reasons to have the docs on T.P.O and RTD ?

  