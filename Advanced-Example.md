This is an advanced example on how to use this build system.

# Tasks
## build
This task will build everything, it will search for files ending with `.c` and then compile each of them to `.o` with the same name and sub directory (this time under build folder tho). Note that it will only compile if the file has changed.

Then it will link all the .o files into a program

## clean
This task will simply delete the output folder

## run
This will simply run the program (must build first)

# Config

```json
{
    "tomatobuild": 1,
    "project": "Advanced_Example",
    "input_folder": "./",
    "output_folder": "./build/",

    "variables": {
        "gcc_params": "-Wall -Wextra"
    },

    "tasks": [
        {
            "name": "build",
            "rules": [
                {
                    "input_regex": "(.+)\\.c",
                    "output_file": "$1.o",
                    "type": "per_file",
                    "command": "gcc $gcc_params -c $input_file -o $output_file",
                    "dir_recursive": true,
                    "error_matcher": "gcc_error_matcher"
                },
                {
                    "input_regex": "(.+)\\.o",
                    "output_file": "program",
                    "type": "files_as_args",
                    "force_rebuild": true,
                    "command": "gcc $gcc_params $input_file -o $output_file",
                    "dir_recursive": true,
                    "error_matcher": "gcc_error_matcher"
                }
            ]
        },
        {
            "name": "clean",
            "pre_commands": [
                "rm -r $output_folder"
            ]
        },
        {
            "name": "run",
            "pre_commands": [
                "$output_folder/program"
            ]
        }
    ]
}
```