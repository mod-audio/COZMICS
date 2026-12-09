# COZMIC
Ambient tool with 4 asynchronous delay lines interconnected to generate continuously evolving, and meditative soundscapes. 
Plugin lv2 build with Max Gen~ for the Mod Dwarf

Parameters:

Rec      activate inputs record 
Reset   fade out and reset the audio buffers, fade time = time parameter

Mix      wet-dry mix

Time    select time for delay 1 and 2  between 100 and 10000 ms

Double    delay 3 and 4 volume

Reverse    reverse the delay lines 

Feedback    1 = infinite loop

Crossfeed     delay 1 and  2 feed eachother  and delay 3 and 4 feed eachother 
( !! beware the interaction with feedback )


Speed        select speed ( 1/2x , 1x , 2x ) for delay 1 and 2

RandSpdOn    Random speed On, override the SPEED selector to apply speed randomly
RandSpeed       How quick the Random speed change

Filter             -100 -> 0 LP , 0 -> 100 HP

Filter_On       filter on/off


Mod Dwarf installation:

• Copy the zwabo-cozmic.lv2 folder to your Mod:
```
  scp -rp <path to zwabo-cozmic.lv2> root@192.168.51.1:/root/.lv2
  ```
DEMO here:  https://www.youtube.com/watch?v=x5tp8ZUNfwM

• Enter password "mod"

• Reboot Mod Dwarf

Links:

Manual    https://mod-audio.github.io/COZMICS/zwabo-cozmic/1.0/manual.html
Forum     https://forum.mod.audio/t/cozmic-asynchronous-delay-lines/10801
Source    source/gen_exported.cpp (Max gen~ export; the generated code is available under GPLv3, see its header)
