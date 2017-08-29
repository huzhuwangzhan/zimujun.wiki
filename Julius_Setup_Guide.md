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

#### Trial 2017/08/22: load input filelist and output command output to txt file
1. Input file: 
The [am-dnn.jconf](https://github.com/julius-speech/dictation-kit/blob/master/am-dnn.jconf), change inside line 18 to 
`-input rawfile 
-filelist filename.txt` 
where filename.txt is a file with wav files e.g. `atom-mac1.wav`. 
2. Output file: 
The [run-osx-dnn.sh](https://github.com/julius-speech/dictation-kit/blob/master/run-osx-dnn.sh) to `./bin/linux/julius -C main.jconf -C am-dnn.jconf -demo -dnnconf julius.dnnconf $* >output.txt`
Then we could just read the last line in the output.txt. 
e.g. 'sentence1:  初めまして 、 初めまして 、 集め まし て 、 新居 に は 遠く 財閥 、 彩 と 屋外 廻す 、 日本 人 です か 、 わたし も 兄 本陣 です か 、 日本 人 、 やめ て ね 。'
3. [Documentation of Julius](http://pumath.dl.osdn.jp/julius/47534/Juliusbook-4.1.5.pdf)

#### Todo: 
1. Google speech 2 text
2. Play with Julius, with different settings as well as different input file format such as `-input mfcfile # HTK format parameter file (MFCC) ` or `RAW(16bit(signed short),mono,big-endian) `


#### Japanese native resources using Julius
[How to use Julius](http://www.f.waseda.jp/kikuchi/tips/julius.html)

[Run Julius in Python subprocess](http://blog.livedoor.jp/sce_info3-craft/archives/9248622.html)

[Various Julius Releases](https://osdn.net/projects/julius/releases/)

[Establish a post request server with Julius recognition](http://qiita.com/sayonari/items/65a5aea83d1fadac7d5c)

[Julius for english?](http://aidiary.hatenablog.com/entry/20130706/1373093810)