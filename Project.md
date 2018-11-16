to create a project you will need to create a json file named `tomatobuild.json`

inside it you must have `tomatobuild` field, this contains the version of the configuration (for comparability)

# `tomatobuild`
Right now just set to 1

# `project`
This is the project names, if there are multiple sub folders with tomatobuild in them you can use the project name to select which project to run the tasks on.

# `input_folder`
this is where all the input files are located in relative to the project file.

# `output_folder`
this is where to put all the output files.

# `tasks`
This is a list of [tasks](Tasks).

# `variables`
this is a key-value map allowing you to set variables global to this project, each task and rule will be able to use these variables.

# `environment`
this is a key-value map allowing you to set environment variables global to this project, each task and rule will be able to use these variables.