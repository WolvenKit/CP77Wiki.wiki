# Archives
_**Not all archives are well documented at this time.**_
* basegame_5_video
* audio_1_general
* audio_2_soundbanks
* lang_en_voice

## Extracting/Playing video files

Using [CyberPunk2077 tools](https://github.com/WolvenKit/CP77Tools) decompress **basegame_5_video.archive** located at `<InstallLocation>\Cyberpunk 2077\archive\pc\content`. This contains videos for menu, effects, in-game adverts and more.

<a href="url"><img src="https://user-images.githubusercontent.com/75670089/101470282-a835a700-38fa-11eb-9229-77a55f8e0149.png" align="center" height="500" width="600" ></a>

They exist as Bink/Bink 2 files that can be played via [RadTools](http://www.radgametools.com/bnkdown.htm)


## Extracting/Playing audio files

Use [ww2ogg](https://github.com/hcs64/ww2ogg) to convert decompressed archive audio to .ogg format, [Revorb](https://cloudflare-ipfs.com/ipfs/QmVgjfU7qgPEtANatrfh7VQJby9t1ojrTbN7X8Ei4djF4e/revorb.exe) to get smaller and cleaner files that can be played through VLC, as well as [ffmpeg](https://ffmpeg.org/download.html) for convenient playback. This conversion will be executed via command line.

To execute a conversion:  
`.\ww2ogg.exe "<!AudioFilePath!>.wem" --pcb packed_codebooks_aoTuV_603.bin`  
_The argument on the end is important so as not to return gibberish audio files._ 

It is also recommended to turn down volume on playback.

Playback can be executed through ffmpeg.  
`ffplay.exe <!AudioFilePath!>.ogg`   

VLC can be used if run through Revorb.  

[Foobar2000](http://www.foobar2000.org) can also be used along with [vgmstream plugin](https://www.foobar2000.org/components/view/foo_input_vgmstream) installed through foobar2000 preferences page.


***
Pulled from [Issue 3](https://github.com/WolvenKit/CP77Wiki/issues/3)
