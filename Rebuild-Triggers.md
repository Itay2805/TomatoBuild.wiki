Rebuild triggers allows to give some more logic on how and when to rebuild a file.

# `c_header_changed`
This will use `gcc` with `-H` and `-fsyntax-only` options (along with custom options if needed) to find all the header files included in the C file, and track their changes, so if you change the header it will rebuild the C file.