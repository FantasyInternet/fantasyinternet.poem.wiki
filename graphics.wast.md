    screen
    font

    set_blending_mode <mode>    ~ 0=replace, 1=alpha blend, 2=alpha lock
    set_opacity <0-255>
    set_color <color>
    create_image <width> <height>
    rgb <red> <green> <blue> [<alpha>]
    pset [<image>] <x> <y> [<color>]
    pget [<image>] <x> <y>
    rect [<image>] <x> <y> <width> <height> [<color>]
    line [<image>] <x1> <y1> <x2> <y2> [<color>]
    draw_image <src_img> <src_x> <src_y> <dest_img> <dest_x> <dest_y> <width> <height>

    set_font <image> <tile_width> <tile_height>
    set_cursor <x> <y>
    get_cursor_x
    get_cursor_y
    draw_text [<image>] <text>

# Examples

## Semitransparent colors

    include "fantasyinternet.poem/display.poem"
    include "fantasyinternet.poem/graphics.wast"

    var bobs = array

    export "init" init
      set_display_mode 1 40 22
      set_frame_rate 12 `frames per second`
      add_bob screen:height*1 screen:height*1 rgb 255 0 0 127
      add_bob screen:height*2 screen:height*2 rgb 0 255 0 127
      add_bob screen:height*3 screen:height*3 rgb 0 0 255 127

    export "step" step
      for bob in bobs
        move_bob bob

    export "display" display
      set_blending_mode 0 ~ pixel override
      cls
      set_blending_mode 1 ~ alpha blending
      for bob in bobs
        draw_bob bob
      display_memory

    func add_bob x y color
      var bob =
        :x = x
        :y = y
        :c = color
        :vx = 1
        :vy = 1
      array_push bobs bob

    func move_bob bob
      if bob:x < 0
        bob:vx = abs bob:vx
      if bob:y < 0
        bob:vy = abs bob:vy
      if bob:x > screen:width
        bob:vx = -1 * abs bob:vx
      if bob:y > screen:height
        bob:vy = -1 * abs bob:vy
      bob:x += bob:vx
      bob:y += bob:vy

    func draw_bob bob
      rect bob:x-8 bob:y-8 16 16 bob:c


## Colored text (lock alpha)

    include "fantasyinternet.poem/display.poem"
    include "fantasyinternet.poem/graphics.wast"
    include "fantasyinternet.poem/read_image.poem"

    export "init" init
      read_image "node_modules/fantasyinternet.poem/font.png" #load_font

    func load_font success img req_id
      if success
        set_display_mode 1 160 90
        set_font img 8 8
        draw_text "Hello there!\n"
        set_blending_mode 2 ~ alpha lock
        rect font 0 0 font:width font:height rgb 255 0 0
        set_blending_mode 0
        draw_text "Red!\n"
        set_blending_mode 2 ~ alpha lock
        rect font 0 0 font:width font:height rgb 0 255 0
        set_blending_mode 0
        draw_text "Green!\n"
        set_blending_mode 2 ~ alpha lock
        rect font 0 0 font:width font:height rgb 127 127 255
        set_blending_mode 0
        draw_text "Blue!\n"
        display_memory
      else
        set_display_mode 0 80 20
        print "Error loading font!"

