Inside each task you can configure rules.

Rules will search for files and then run some commands on them.

# `type`
This is the type of the rule, currently there are two types

## `per_file`
This will run the command on each file

## `files_as_args`
This will combine all the file names as arguments and then run the command *once*

So if the following files are matched:
* test1.c
* test2.c
* test3.c

then the output_file variable will look like: `test1.c test2.c test3.c`

# `input_regex`
This field allows you to give the rule a regex, this regex will be matched against each file, checking if it should get compiled (note that you can not use variables in it right now).

# `output_file`
This is the output pattern, if the rule type is `per_file` then you can use the regex replace groups in this field.

for example if the input regex is `(.+)\\.c`, I can have the output file pattern be `$1.o` (the first group is the filename and it adds .o)

# `command`
In here you specify the command to run.
This command has access to the task's variables, project's variables and to 2 more special variables `input_file` and `output_file` which contain the matched input file and the generated output file

# `dir_recursive`
this is a boolean field telling if the rule should iterate all the sub folders or just the top level folder

# `force_rebuild`
If this is set the modification time will be ignored. When set to false (or not set at all), if the file wasn't changed it won't be matched, this allows you, for example, to only run GCC on files that changed, and ignore ones that were not changed, and then just link them all.

# `variables`
this is a key-value map allowing you to set variables only local to this rule

# `environment`
this is a key-value map allowing you to set environment variables only local to this rule

# `error_matcher`
This allows you to set an [error matcher](Error-Matcher)