Error matchers allows the build system to detect errors given by compilers, so it will stop the compilation and note the error

Eventually this will be super configurable but right now I only have support for `gcc_error_matcher`, which checks if the compilation of gcc was aborted and if so it will stop the build system.

The idea is that you will be able to define your own error matchers, and that it will be able to give report with all the errors and such in a json file so that you can use some other program to view/parse the errors or whatever.