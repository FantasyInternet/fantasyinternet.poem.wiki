    get_input_position
    get_input_selected
    get_input_key
    set_input_type <type>
    set_input_position <start> [<length>]
    get_input_text
    set_input_text <string>
    replace_input_text <search> <replace> [<from_pos>]

# Examples

## Notepad

    include "fantasyinternet.poem/display.poem"
    include "fantasyinternet.poem/text_input.poem"

    export "init" init
      set_display_mode 0 40 10

    export "step" step
      var txt = get_input_text
      var pos = get_input_position
      var len = get_input_selected
      cls
      print (string_slice txt 0 pos)
      print "\u001b[s\u001b[30;47m"
      print (string_slice txt pos len)
      print "\u001b[0m"
      print (string_slice txt pos+len (string_length txt))
      print "\u001b[u"
