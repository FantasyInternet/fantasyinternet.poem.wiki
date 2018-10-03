    read <path> <#callback>
    write <path> <data> <#callback>
    delete <path> <#callback>
    list <path> <#callback>
    head <path> <#callback>
    post <path> <data> <#callback>

## Examples

# Print source code

    include "fantasyinternet.poem/display.poem"
    include "fantasyinternet.poem/filesystem.poem"

    export "init" init
      set_display_mode 0 80 20
      read "./boot.poem" #callback

    func callback success data req_id
      if success
        println data
      else
        println "Error reading file!"

