    start_tone <channel> <frequency> <volume> <type>
    stop_tone <channel>

# Examples

## Play a song

    include "fantasyinternet.poem/display.poem"
    include "fantasyinternet.poem/audio.poem"

    var a = 55
    var semi = 1.0594630943592953

    var pos = -1
    var last_tone
    var vol = 1
    var song = 
      27;27;27;24;24;24;20;20;20;15;15;15       ~ Daisy, Daisy,
      17;19;20;17;17;20;15;15;15;15;15;15       ~ Give me your answer, do!
      22;22;22;27;27;27;24;24;24;20;20;20       ~ I'm half crazy,
      17;19;20;22;22;24;22;22;22;22;22          ~ All for the love of you!
      24;25;24;22;27;27;24;22;20;20;20;20       ~ It won't be a stylish marriage,
      22;24;24;20;17;17;19;17;15;15;15;14       ~ I can't afford a carriage, (oh)
      15;20;20;24;22;22;15;20;20;24;22          ~ But you'll look sweet on the seat
      24;25;27;24;20;22;22;15;20;20;20;20;20;20 ~ Of a bicycle built for two!

    export "init" init
      set_display_mode 0 80 20
      print "Playing some music..."
      set_step_interval 256

    export "step" step
      var tone = song[pos++]
      if tone == null
        stop_tone 0
      else
        play_tone tone

    func play_tone tone channel
      if tone == last_tone
        vol /= 2
      else
        vol = 1
      var freq = 1
      for i in range 0 `to` tone
        freq *= semi
      freq *= a
      start_tone channel freq vol
      last_tone = tone
