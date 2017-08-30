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
example: 
```import subprocess
import pyautogui
import time
import os
INPUT_AUDIOFILE = 'audio_5_10s.wav'
INPUT_FILE = 'helloworld.txt'
if not os.path.isfile(INPUT_FILE):
    f = open(INPUT_FILE,'w')
    f.close()
command = 'open -a Audacity '+INPUT_AUDIOFILE
p = subprocess.Popen(command, shell=True,stdout= subprocess.PIPE)
time.sleep(3)
pyautogui.hotkey('shift','space')
command = 'open -a TextEdit '+INPUT_FILE
p = subprocess.Popen(command, shell=True,stdout= subprocess.PIPE)
time.sleep(3)
pyautogui.press(['fn','fn']) 
```