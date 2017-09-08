[Enable Mac Dictation Tool](https://support.apple.com/en-us/HT202584)

[Convert audio to text using audacity and mac dictation](https://www.leveluplunch.com/blog/2013/12/30/convert-recorded-audio-text-using-osx-dictation-audacity-soundflower/)

[Use mac dictation inside python](https://stackoverflow.com/questions/25717213/using-mac-s-dictation-inside-python)

[Use google voice in mac](http://www.showcasemarketing.com/ideablog/transcribe-mp3-audio-to-text-mac-os/)

[Google Mac Assistant](https://github.com/vanshg/MacAssistant)

[A MacOS voice commander](https://github.com/floere/james)

[pypi/SoundFile](https://pypi.python.org/pypi/SoundFile/0.8.1)

### Auto Dictation Trial
1. Following [Use mac dictation inside python](https://stackoverflow.com/questions/25717213/using-mac-s-dictation-inside-python), we need to install PyObjC first using ```pip install -U pyobjc```
2. Install pyautogui using ```pip install pyautogui```
3. Double press 'fn' after import pyaudogui, using ```pyautogui.press(['fn','fn'])```
4. Install soundfile and sounddevice using ```pip install soundfile```,```pip install sounddevice``` and ```brew install portaudio```, ```pip install pyaudio```,```pip install pydub```.
example of running all these automatically (make sure your dictation using soundflower channel 2): 
```import subprocess
import pyautogui
import time
import os
import soundfile as sf
import sounddevice as sd
import subprocess
INPUT_AUDIOFILE = 'audio_5_10s.wav'
INPUT_FILE = 'helloworld.txt'
if not os.path.isfile(INPUT_FILE):
    f = open(INPUT_FILE,'w')
    f.close()
#Method 1-------
# command = 'open -a Audacity '+INPUT_AUDIOFILE
# p = subprocess.Popen(command, shell=True,stdout= subprocess.PIPE)
# time.sleep(3)
# pyautogui.hotkey('shift','space')
#Method 2-------
data, samplerate = sf.read(INPUT_AUDIOFILE)
# sd.query_devices()
sd.play(data,samplerate,device=3)
# ----
command = 'open -a TextEdit '+INPUT_FILE
p = subprocess.Popen(command, shell=True,stdout= subprocess.PIPE)
time.sleep(3)
pyautogui.press(['fn','fn'])
```

### How to Add Punctuation
#### Requirements
- Inputs: Soundwave data array
- Intermedia Outputs: audio breaks with time stamps
- Final Outputs: text breaks with punctuatation

[A good reference article](https://github.com/jiaaro/pydub/issues/169)
```
# break sound wave based on quietness
from pydub import AudioSegment
from pydub.silence import split_on_silence
from pydub.playback import play

INPUT_AUDIOFILE = 'Chinese_story_wav.wav'
sound_file = AudioSegment.from_wav(INPUT_AUDIOFILE)
print('average loudness of the sound is ', sound_file.dBFS)
audio_chunks,non_silent_ranges = split_on_silence(sound_file,min_silence_len=500,silence_thresh=-40)
for i, chunk in enumerate(audio_chunks):
    if not os.path.exists("./splitAudio/"):
        os.mkdir("./splitAudio/")
    out_file = ".//splitAudio//chunk{0}.wav".format(i)
    print("exporting", out_file)
    chunk.export(out_file, format="wav")

```
* What is the difference between 0 dB and 0 dBFS?
In summary - decibels are used to describe differences or changes in level. 0 dB means 'no change'.
Values in dBFS are used to describe signal levels in comparison with the highest level your system can handle.

* Miscellaneous:
Conda install virtual environment better use ```ipython``` argument, like ```conda create -n test1 python=2.7 ipython``` [reference](https://github.com/conda/conda/issues/1304)