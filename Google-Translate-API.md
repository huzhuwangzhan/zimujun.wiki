#### 8/22/2017
1. Prepare Google translate API
* Install google cloud sdk: https://cloud.google.com/sdk/docs/quickstart-mac-os-x
* Translate API quickstart: https://cloud.google.com/translate/docs/getting-started
Access token:
 
```Minmings-MacBook-Pro:~ PikeZHAO$ gcloud auth list
Minmings-MacBook-Pro:googlecloudSDK PikeZHAO$ gcloud auth activate-service-account --key-file=zimujun-xxxxx.json 
Activated service account credentials for: [zimujun@zimujun-177606.iam.gserviceaccount.com]
Minmings-MacBook-Pro:googlecloudSDK PikeZHAO$ gcloud beta auth application-default login
Minmings-MacBook-Pro:googlecloudSDK PikeZHAO$ export GOOGLE_APPLICATION_CREDENTIALS=/Users/PikeZHAO/Documents/Study/CS/huzhu/googlecloudSDK/zimujun-28017ecc37ae.json
Minmings-MacBook-Pro:googlecloudSDK PikeZHAO$ gcloud auth application-default print-access-token
xxxxxxxxxxxxxxxxxxxx
```
2. Use Google translate API in python code
[Tutorial](https://github.com/GoogleCloudPlatform/python-docs-samples/tree/master/translate/cloud-client)
```
python snippets.py list-languages
>>> import snippets
>>> snippets.translate_text('zh','初めまして')
Text: 初めまして
Translation: 很高兴见到你，太
Detected source language: ja
>>> snippets.translate_text('zh','ほんの気持ちです')
Text: ほんの気持ちです
Translation: 只是一种感觉
Detected source language: ja

```
