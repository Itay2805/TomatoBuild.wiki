A task is made from commands and rules, the reason you might want multiple tasks is for either when you need multiple configurations or for different stuff like cleaning, rebuilding building and so on.

# `name`
This is the task's name, this is also how you would start it

# `rules`
This is a list of [rules](Rules)

# `pre_commands` and `post_commands`
This is a list of commands, it can be used to run commands before and after the rules. The reason you might want it, is for stuff that don't require a rule for matching files, like if you want to run another program or delete files or whatever. You can use task and project variables in the commands and task/project environment variables will be applied. 

# `variables`
this is a key-value map allowing you to set variables only local to this task, each rule will be able to use these variables.

# `environment`
this is a key-value map allowing you to set environment variables only local to this task, each rule will be able to use these variables.
