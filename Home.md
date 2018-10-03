Setup
-----

 - Download [Node.js](https://nodejs.org/)

    $ mkdir my_project && cd my_project
    $ npm init
    $ npm i -D poetry-compiler fantasyinternet.poem

Code
----
Edit file `boot.poem` :

    include "fantasyinternet.poem/display.poem"

    export "init" init
      set_display_mode 0 80 20
      print "Hello Fantasy Internet!"

Compile
-------
Download [CyberTerminal](https://github.com/FantasyInternet/cyberterminal)

    $ npx poetry boot.poem -b boot.wasm
    $ [/path/to/]cyberterminal .
