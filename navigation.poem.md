    shutdown
    connect_to <url>
    get_origin_url
    get_base_url
    set_base_url <url>

# Examples

## get url

    include "fantasyinternet.poem/display.poem"
    include "fantasyinternet.poem/navigation.poem"
    include "fantasyinternet.poem/cli.poem"

    var prompt = true

    export "init" init
      set_display_mode 0 80 20
      println "Try reloading this from a subfolder.\n"

    export "step" step
      var url
      if prompt
        println "Origin: " + get_origin_url
        println "Base: " + get_base_url
        print "\n Connect to: "
        prompt = false
      if url = read_line
        connect_to url
        prompt = true
        
