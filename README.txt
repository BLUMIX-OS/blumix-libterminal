Libterminal
==========

A C header library for terminal instruction and message definitions.

Headers
-------

Using as a Git submodule
------------------------

Add this repository to another repository as a submodule. Replace the URL
below with this repository's Git URL:

  git submodule add <repository-url> third_party/libterminal
  git commit -m "Add libterminal submodule"

After cloning the parent repository, initialize its submodules with:

  git submodule update --init --recursive

Add the submodule directory to the compiler's include path:

  gcc -Ithird_party/libterminal -c example.c

Then include the complete public API through the umbrella header:

  #include <libterminal.h>

Or include only the part needed by the translation unit:

  #include <libterminal/defs.h>
  #include <libterminal/msg.h>

You can also include only specific headers, such as
`#include <libterminal/defs.h>` or `#include <libterminal/msg.h>`.
Use the directory containing `libterminal.h` as the include path; for the
submodule path above, that is `-Ithird_party/libterminal`.

Available headers
-----------------

libterminal.h
  Umbrella header. Includes `libterminal/defs.h` and `libterminal/msg.h`.

libterminal/defs.h
  Core integer types and terminal instruction constants.

libterminal/msg.h
  Message and raw-data sending declarations.

The headers are standalone C headers and do not require a separate build step.


