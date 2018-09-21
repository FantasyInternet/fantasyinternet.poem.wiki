Setup
-----
    $ npm init
    $ npm i -D poetry-compiler fantasyinternet.poem

Code
----
File `boot.poem` :

    include "fantasyinternet.poem/display.poem"

    export "init" init
      set_display_mode 0 80 20
      print "Hello Fantasy Internet!"

[See more code examples](./Examples)

Compile
-------
    $ npx poetry boot.poem -b boot.wasm
    $ [/path/to/]cyberterminal .
