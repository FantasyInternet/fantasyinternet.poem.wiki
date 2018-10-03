    read_command
    read_line
    parse_command <string>

# Examples

## Adventure

    include "fantasyinternet.poem/display.poem"
    include "fantasyinternet.poem/cli.poem"

    var chance

    export "init" init
      set_display_mode 0 80 20
      cls
      chance = 3
      println "You go north."
      println "You encounter a grue."
      println "\nWhat do you do?"
      prompt

    export "step" step
      var command
      if chance > 0
        if command = read_command
          if command:0
            print "Sorry.. I don't know how to " + (array_shift command)
            if command:0 == "the"
              array_shift command
            if command:0
              print " the " + (array_join command " ")
            println ".."
            chance--
          prompt
      elsif chance == 0
        println "You got eaten by a grue."
        println "Game over."
        chance--
      elsif chance > -5
        chance--
      else
        init

    func prompt
      print "\n > "
