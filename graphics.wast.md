    screen
    font

    set_blending_mode <mode>
    create_image <width> <height>
    rgb <red> <green> <blue> [<alpha>]
    pset [<image>] <x> <y> <color>
    pget [<image>] <x> <y>
    rect [<image>] <x> <y> <width> <height> <color>
    draw_image <src_img> <src_x> <src_y> <dest_img> <dest_x> <dest_y> <width> <height>

    set_font <image> <tile_width> <tile_height>
    set_cursor <x> <y>
    get_cursor_x
    get_cursor_y
    draw_text <text> [<image>]
