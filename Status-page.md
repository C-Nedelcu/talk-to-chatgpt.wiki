This page will provide information and support about the current status of Talk-to-ChatGPT.
If OpenAI update ChatGPT and break support for this extension, I will update the status here.

* Current version on Chrome Store: v2.6.2 (NOT latest)
* Current version on Edge Store: v2.6.2 (NOT latest)
* Current version on GitHub available for manual install: v2.7.0 (latest) read the home page to find out how to install manually

# Current status: ISSUES WITH ELEVENLABS TEXT-TO-SPEECH, A FIX WAS CREATED, PENDING DISTRIBUTION ON CHROME/EDGE EXTENSION STORES
16/09/2023: a new version has been uploaded (v2.7.0) it is pending approval on Chrome and Edge stores. Meanwhile, you can try installing it manually if you want. Installation instructions can be found on the project home page.
---
15/09/2023: lots of users are reporting issues with text to speech. A bugfix is being prepared, the extension should update to 2.7.0 shortly.
---
14/09/2023:

No issues at the moment, Talk-To-ChatGPT should work fine provided you are using Google Chrome (Desktop) or Microsoft Edge (Desktop). Reminder: other browsers are not supported due to API incompatibility.

As long as you have the latest version installed on your web browser, the extension should work.
If it doesn't, check the settings: try changing the voice settings, reset everything to default values. Try changing the voices and languages. 

1. This extension is only designed for Chromium-based desktop browsers such as Google Chrome or Microsoft Edge. If it doesn't work in your specific browser, it's because your browser doesn't support the necessary APIs. There is no need to contact us to add support to another browser, we can't do anything about it. Support for these APIs must be implemented by the browser itself.

2. What to do if the computer isn't recognizing text when you speak? Did you make sure to give permission to use your microphone? Is the microphone recording volume high enough? Check this [speech recognition test page](https://www.google.com/intl/en/chrome/demos/speech.html). If the speech recognition isn't working on that page, then it won't work on Talk-to-ChatGPT. Also, for Mac users, make sure your laptop's lid isn't in a closed state (because of [this](https://thehackernews.com/2018/10/apple-macbook-microphone.html)).

3. What to do if the bot's voice is scrambled, jammed, or not working at all? Try opening the settings and changing the bot's voice to a different option. Also make sure the talking speed is set to 1. Sometimes, voices listed in the text-to-speech API don't work correctly, for some reason.

4. What if it worked well for a bit, and suddenly nothing works correctly anymore? In that case, try restarting your browser. There is sometimes [a bug with Chromium's voice API](https://stackoverflow.com/questions/21947730/chrome-speech-synthesis-with-longer-texts), when the bug occurs, it can completely jam the API until you restart your browser.

5. Do you have another problem that isn't listed here? Please visit the [project page](https://github.com/C-Nedelcu/talk-to-chatgpt), read the FAQ section, and if you answer still isn't in there, please ask your questions by clicking on the 'Issues' tab at the top of the page.

## If nothing here was helpful and you still have an issue, please click on the 'Issues' tab at the top of the page and describe your issue. I will do my best to address it as soon as possible.