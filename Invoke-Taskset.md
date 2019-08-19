Invoke Taskset
==============

The taskset branch in this repo holds changes that enable organizing tasks with classes - hereafter called taskset - for invoke/fabric2.

It is inspired by [fabric-taskset](https://github.com/kmike/fabric-taskset/).

Example for how the current implementation can be used:

```python
from invoke.tasks import task
from invoke.collection import Collection
import fabric2

context = fabric2.Connection(<host>, user=<user>)


class Taskset(object):
    """
    NOTE: This should be added to the repo
    """
    def __init__(self, context):
        self.context = context
    
    def run(self, cmd, echo=True, **kwargs):
        self.context.run(cmd, echo=echo, **kwargs)


class CliTaskset(Taskset):
    @task
    def which_user(self):
        self.run("whoami")


ns = Collection()
ns.add_collection(Collection.from_class(CliTaskset(context)), name="clitaskset")
```

Tasks
-----
* Save the above to a file and do `inv -c <filename> -l` to list out the tasks (note the missing file extension). Use `inv -c <filename> <taskname>` for running the task (There might be several things to work out to make the above work).
* Add Taskset class to invoke repo.
* See if documentation can be added.
* Make this work (should return `root` instead of the user given in the `Conection` class):

```python
class CliTaskset(Taskset):
    @task
    def which_user(self):
        with self.context.update_config(user="root"):
            self.run("whoami")
```

