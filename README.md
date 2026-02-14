# transcriperPracticePublic
Transcription and summary script made using Whisper and LMStudio
---
## Prerequisits
The "requirements" txt file can be used to install the needed dependencies.\ 
For this I used `python pip install -r requirements.txt` in a Git Bash terminal\ 
## Finding the Audio File
To find the audio filed desired to be transcribed, a relative path approach was used.\ 
The relative path approach looks for a suitable audio file in the `audio` folder. If there's no folder it is made.\ 
If there's no audio file what are you doing, this is a transcriber?\
If there are multiple audio files, _no_, one at a time.
## Transcription
For transcribing, Open-AI's Whisper was used. You can use whichever model best suits your use case, a basic table featuring the models was left in the notebook.\ 
The initial result of the transcription is displayed in Markdown.
## LLM Processing
To make the transcripted text evn more usable, the LM Studio sdk was  'implemented'.\ 
For this purpose an instillation of LM Studio is **required**.\ 
Since my laptop is _mid_ at best, a headless instance of `lms` was used.\ 
The headless `lms` instance was achieved via a separate bash terminal (to sooth my need for order) with the following code: `lms server start'.\ 
## Thank you!
