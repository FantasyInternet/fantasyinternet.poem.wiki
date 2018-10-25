Getting started
===============

What you need
-------------
In order to make games and apps with fantasyinternet.poem, you need to have the following software downloaded and installed:

 - [CyberTerminal](https://github.com/FantasyInternet/cyberterminal) to test and run your apps in.
 - [Node.js](https://nodejs.org/en/) to run the compiler and other tools with.
 - A code editor! Any good text-editor will do, but I recommend [Visual Studio Code](https://code.visualstudio.com/), since a [Poetry extension](https://marketplace.visualstudio.com/items?itemName=poeticAndroid.vscode-poetry) is available for it.

Creating a new project
----------------------
 1. Start up Visual Studio Code.
 2. Open a new folder (*File &rarr; Open Folder...*)  
    Create a new folder for your project somewhere and open it.
 4. The project needs to be initialized and install the Poetry compiler and libraries.  
    Open the terminal (*View &rarr; Terminal*) In the terminal type:  
    `npm init -y && npm i -D poetry-compiler fantasyinternet.poem`
 5. Create a new file called `boot.poem`. (Click on *New file* at the top of the explorer panel to the left.)


Workflow
--------
 1. Edit the code in `boot.poem`.
 2. Compile the Poetry code to WebAssembly.
 3. Test it by running it in CyberTerminal.
 4. Repeat!

### Edit
The boot file is the entrypoint of any fantasy internet app, so this is where you put your code. A simple example could be:

    include "fantasyinternet.poem/display.poem"

    export "init" init
      set_display_mode 0 80 20
      print "Hello Fantasy Internet!"

Remember to save. 😉

### Compile
Before the app can be run, it needs to be compiled into WebAssembly. This is done by entering the following command into the terminal:

    $ npx poetry boot.poem -b boot.wasm

### Run
Running the app can be done it a couple of ways. If you know where the CyberTerminal executable is located or it's in your system's command path, you can start it from the command prompt with the following command:

    $ [/path/to/]cyberterminal .

You can also launch CyberTerminal the same way you launch any other app and then enter in the full path to your project folder.

If you run your app with the above code, it should read `Hello Fantasy Internet!` in the CyberTerminal window.

### Repeat
You can change the greeting in the example by editing the last line in the code. Change it to anything you want. 🙂

Make changes to `boot.poem`, save, compile and run again.

To learn more, take a look at the other pages in the sidebar.

Also be sure to check out the [Poetry documentation](https://github.com/FantasyInternet/poetry/wiki).

Have fun! 😃