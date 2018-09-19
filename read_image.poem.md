    read_image <path> <#callback>

Example callback:

    func read_cb success image req_id
      if success
        draw_image image 0 0 screen 100 100 image:width image:height
      else
        log "Error reading image!"
