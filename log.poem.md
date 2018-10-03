    log <string>
    log_numbers <numbers...>

# Examples

## Loggin to the console

    include "fantasyinternet.poem/display.poem"
    include "fantasyinternet.poem/log.poem"

    export "init" init
      set_display_mode 0 80 20
      print "Press F12 or Ctrl+Shift+I to open console!"
      log "Oh hey! You found the console! 🤓"
