[Julius Github Page](https://github.com/julius-speech/julius)

### Trial 2017/08/21
- Successfully ran Julius Dictation-kit tool which takes an plug-in mic audio input
and outputs Japanese subtitles.
- How to Set up Dictation-kit tool
1. Install git lfs
2. Git clone [this page](https://github.com/julius-speech/dictation-kit)
3. Total size 2 gb of model files, once downloaded, run 'sh run-osx-*.sh'
- Next step: modify the inputs and outputs of the dictation tool
1. the [main.conf](https://github.com/julius-speech/dictation-kit/blob/master/main.jconf) line 233 listed input options to change and line 323 listed output options
2. need to change [am-dnn.jconf](https://github.com/julius-speech/dictation-kit/blob/master/am-dnn.jconf) to change input channel. 
e.g. `-input rawfile`
3. quicktime records and saves file in m4a format in 2 channels, need to convert to 1 channel wav file format.
Note: The file format from quicktime audio record is m4a, you could use itunes to change the format to 16bit, sample rate 16kHz and mono channel. 
`Convert a song’s file format Choose iTunes > Preferences, click General, and click Import Settings.
In the Import Using pop-up menu, choose the format you want to convert songs to, and click OK to save the settings. Select one or more songs in your library and choose File > Create New Version > Create [format] Version.`
Or [Audio format conversion cheat sheet (aka how to)](http://stefaanlippens.net/audio_conversion_cheat_sheet/)

[Good Japanese beginner lesson](https://www.jpmarumaru.com/tw/minnanoChapter.asp)

#### todo: modify outputs of the dictation tool