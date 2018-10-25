    load_process <wasm>
    process_status   <pid>
    step_process     <pid>
    display_process  <pid>
    callback_process <pid> <table_index> <args...>
    kill_process     <pid>
    transfer_memory  <from_pid> <from_offset> <length> <to_pid> <to_offset>

# Examples

## External counting app

    include "fantasyinternet.poem/display.poem"
    include "fantasyinternet.poem/filesystem.poem"
    include "fantasyinternet.poem/process.poem"

    var counter_pid
    var msg

    export "init" init
      set_display_mode 0 80 20
      print "Loading counter.wasm..."
      read "./counter.wasm" #load_my_process
      set_step_interval 1000

    func load_my_process success data req_id
      if success
        counter_pid = load_process data
        println "dONE!"
      else
        println "ERR! Did you forget to compile counter.poem?"

    export "step" step
      if counter_pid && (process_status counter_pid) == 2
        step_process counter_pid
        println msg

    export "env.print" print_for_counter offset len
      msg = binary_string len
      transfer_memory counter_pid offset len 0 (address_of msg)

counter.poem:

    import "env" "print" print 2 1
    export_memory "memory"

    var count=0

    export "step" step
      var msg = (count++) + " mississippi!"
      print (address_of msg) (size_of msg)
