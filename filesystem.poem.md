    read <path> <#callback>
    write <path> <data> <#callback>
    delete <path> <#callback>
    list <path> <#callback>
    head <path> <#callback>
    post <path> <data> <#callback>

Example callback:

    func read_cb success data req_id
      if success
        print data
      else
        print "Error reading file!"
