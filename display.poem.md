    get_native_display_width
    get_native_display_height
    set_display_mode <mode> <width> <height> [<visible_width> <visible_height>]
    print <string>
    println <string>
    cls
    display_memory <image>
    set_frame_rate <fps>
    set_step_interval <milliseconds>

# Examples

## Hello world

    include "fantasyinternet.poem/display.poem"

    export "init" init
      set_display_mode `to` 0 `(text mode) at` 2 `columns by` 2 `rows`
      print "👋🌍"


## Static noise in native resolution

    include "fantasyinternet.poem/display.poem"
    include "fantasyinternet.poem/graphics.wast"
    import "Math" "random" rnd 0 1

    var grain=1
    var pixels_painted=0

    export "init" init
      set_step_interval 0 ~ step as fast as possible!

    export "step" step
      var w = get_native_display_width
      var h = get_native_display_height
      if screen:width != w || screen:height != h
        set_display_mode 1 `(pixel mode)` w `by` h `pixels`
      set_color (rgb (255*rnd))
      rect (screen:width * rnd)-grain (screen:height * rnd)-grain grain*2 grain*2
      pixels_painted += grain*grain

    export "display" display
      display_memory ~ always needed when in pixel mode
      if pixels_painted > screen:width*screen:height
        grain--
      else
        grain++
      pixels_painted=0
