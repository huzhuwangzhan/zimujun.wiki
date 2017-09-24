Welcome to the zimujun wiki!

### Road map
1. noise reduction for multisensory signals using ICA
1.1 ICA
1.2 clean wav to multiple sub-wav: Finished. 
2. speech to text
3. text translation
4. plug in to movie and run 

### Potential good resources:
- [Unlimited google translate API](http://py-googletrans.readthedocs.io/en/latest/)
- [Speech to Text Platform Comparison](https://www.jiqizhixin.com/articles/2017-06-26-4)

speech to text: 
1. https://speech-to-text-demo.mybluemix.net/

translation
1. Google translate API
Install google cloud sdk: https://cloud.google.com/sdk/docs/quickstart-mac-os-x
Translate API quickstart: https://cloud.google.com/translate/docs/getting-started
```$ gcloud auth list 
$ gcloud auth activate-service-account --key-file=zimujun-xxxxxxx.json   
Activated service account credentials for: [zimujun@zimujun-177606.iam.gserviceaccount.com]   
$ gcloud beta auth application-default login   
$ export GOOGLE_APPLICATION_CREDENTIALS=/Users/PikeZHAO/Documents/Study/CS/huzhu/googlecloudSDK/zimujun-28017ecc37ae.json   
$ gcloud auth application-default print-access-token   
xxxxxxxxxxxxxxxxxx
``` 
#### Wrap-up 1st stage - 2017/09/23
Python environment:Python2.7 (DC's conda env is audio, source activate it first)
Script: utilities.py in development branch
Completed functions: 
- split non silence parts from a speech audio and save them into a directory:splitAudio()
- dictating non silent audios to text using Mac dictation tool:audio_2_text()
- translate into a different language: translate_fileio()

Limitations:
- this implementation assumes the input audio has pure human speech voice with silence;
if the audio has speech mixed with background music or other sounds, the dictation performance is 
very bad;
- also the Mac dictation tool is not robust and if we can find a better dictation tool that would be best

Next Phase TO-DO:
- Detect and identify human speech from a video of different sounds, for example, an audio of 20 seconds, human speech in the first 10 seconds, engine sound in the 2nd 10 sounds, how to only identify and feed the 1st 10 seconds human voice chunk to dictation? maybe to use [google audioset data](https://research.google.com/audioset/ontology/human_voice_1.html)  to train a deep learning model? 
- Separate speech from background, music sounds: this is needed when human speech are mixed with other sounds at the same time, we need to extract human sound before feeding to dictation. We identified several tools listed here [voice separation](https://github.com/huzhuwangzhan/zimujun/wiki/Voice-Separation), we tried the 2nd tool which works okay with some noisy sound generated in the background; To use the 1st deep learning frame we need to request the [iKala dataset](http://mac.citi.sinica.edu.tw/ikala/) from the author.
- A better, more robust dictation tool?! 


