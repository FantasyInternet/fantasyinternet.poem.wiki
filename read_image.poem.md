    read_image <path> <#callback>

# Examples

## Load and show image file

Place any image into the folder and rename it to `image.png`.

    include "fantasyinternet.poem/display.poem"
    include "fantasyinternet.poem/read_image.poem"

    export "init" init
      set_display_mode 0 80 20
      print "Loading image.png..."
      read_image "./image.png" #load_my_image
      set_step_interval 1000

    func load_my_image success img req_id
      if success
        set_display_mode 1 img:width img:height
        display_memory img
      else
        println "ERR! Place image.png in this folder"

