# Karen AI Assistant

## Description
- Android application powered by Tasker and Google Gemini AI
- Karen AI Assistant is a powerful Android AI Assistant which not only chats but also web search live information, automate tasks, productivity, and intelligent device interaction.

## Features
- Default assistant app integration
- Dual AI Agents
  - Auto mode: AI chooses who will respond between Karen and Kalita, depending on the context of the conversation
  - Karen mode
  - Kalita mode
  - Alternate mode: The responses alternated between Karen and Kalita in a balanced manner, regardless of context
  - Random mode: The system responds randomly between Karen and Kalita, regardless of context
- Voice Chat & Text Chat
- Continue with or without You
  - Generate text with history without additional prompt
- Screen Info
  - Reads any texts on your screen
  - Requires this app to be set as default assistant app
- Latest/System/Auto Screenshot
- Front/Rear/Latest Camera
- Files
  - Support all mime types
- Apps
  - Launch any apps (offline if app name (ignore case) or package name match)
  - Show all installed apps with "list" (ignore case)
  - Launch YouTube Music with song keywords (ignore case). Example: "youtube music i see stars running with scissors"
  - Launch a package name with a specific class name separated with slash "/". Example: com.google.android.apps.bard/com.google.android.apps.bard.shellapp.BardEntryPointActivity
  - Launch an app with the specific URL data separated with a comma ",". Example: tradingview,https://www.tradingview.com/symbols/BTCUSD/?exchange=CRYPTO&utm_source=androidapp&utm_medium=share
- Search Song Lyrics/Chords in currently played music
- Reads any URL content
- Web Search
- Add/update/delete calendar events
- Real time weather info
- Create Image
  - Can create image in Chat without toggling to the Create Image feature
- Edit Image
  - Edit image via Java Code 
- Modify AI Agents name and personalization
- User personalization
- Multi languages
- System Speech and ElevenLabs Speech
- Workspace
  - Files in the workspace folder will be uploaded immediately if Workspace feature is on
- Java Code
  - Prompt to control device via Java Code BeanShell automatically
  - Does not allow Root nor ADB Shell nor Shizuku
  - Can run Java Code in Chat without toggling to the Java Code feature
- Shell
  - Prompt to run Shell commands
  - Can run Shell in Chat without toggling to Shell feature
- Accuracy of any mathematical calculations using Shell and Java Code (without toggling to Shell nor Java Code feature)
- MCP Workspace
  - Modern MCP version 2026-07-28
  - Documentation: https://modelcontextprotocol.io/docs/2026-07-28
  - For example, you can use MCP Service in MT Manager app so that AI has the ability to modify APKs
- Dual API mode
  - https://generativelanguage.googleapis.com/v1beta/interactions
    - Tools url_context in conversation so the AI can read URL content directly even the Web Search feature is turned off
    - Tools code_execution to improve the Java Code BeanShell and Shell feature (if user does not upload any file)
  - https://generativelanguage.googleapis.com/v1beta/models/<model_name>:generateContent
- Information about the actual device free storage, free RAM, battery temperature, & CPU frequency
- Memories
  - Summarizing important memories each time history is cleared
- Recycle bin
  - Files and folders will not be removed permanently by Java Code and Shell functions but will be moved to recycle_bin folder instead
  - Automatic cleanup if the recycle bin reaches 10 MiB after running Java Code BeanShell or Shell
- Read My Text
  - Just paste your copied text and it will be read directly with Speech
- Current Activity and Package
  - Does not require Accessibility Service nor Root

## Advanced Features
These features can only be activated if WRITE_SECURE_SETTINGS permission is granted:
- Auto Screenshot without activating the Accessibility Service
- Screen Info without setting this app as default assistant app

You can grant WRITE_SECURE_SETTINGS permission via Root in Termux/Terminal if your device is Rooted:

`su -c pm grant android.permission.WRITE_SECURE_SETTINGS reiryuki.karenaiassistant`

Or just grant Root to grant android.permission.WRITE_SECURE_SETTINGS automatically if it's asked at boot.

Or via ADB Shell:

`adb shell pm grant android.permission.WRITE_SECURE_SETTINGS reiryuki.karenaiassistant`

## Screenshots
https://t.me/ryukimodsscreenshots/176

## Requirements
- Android 8.1 (SDK 27) and up
- Create your own API key here first (it's free): https://aistudio.google.com/api-keys
- System Speech. If your ROM doesn't have any system Speech then try to install this: https://github.com/reiryuki/Google-Text-to-Speech-Magisk-Module or https://play.google.com/store/apps/details?id=com.google.android.tts

## Download Links and Changelog

v8.6 https://move2link.co/4c3c346
- Fix storage permission issue
- Fix bugs while Memories is disabled and editing history
- System improvements

v8.5 https://move2link.co/eddb042
- Add new model gemini-helium
- Add summarized memories each time you clear history. Editable in Advanced Settings.
- Add top toast if not in the UI and it's clickable to the UI
- Fix double timestamp
- Prevents reading previous URL except the URL is provided by user
- Removes previous Screen Info
- Fix bugs and system improvements

v8.4 https://move2link.co/1abed0d
- Separating files button and features button
- Long press Apps for Current Activity
- Fix function detection and regex bug
- Fix MCP system prompt bug
- Fix wrong tools implementation in New API
- Limit retry count to 3 in Java Code, Shell, and Create Image
- No longer write KarenSearch.html, KarenURLs.txt, KarenPrompt.txt, KarenSystemPrompt.txt, KarenJavaPrompt.txt, & KarenShellPrompt.txt
- Errors handling and system improvements

v8.3 https://move2link.co/98413ef
- Add Voice Chat Loop feature
- Allow Accessibility Service in Java Code feature if the Accessibility Service is enabled
- Automatic cleanup recycle_bin if it reaches 10 MiB after running Java Code BeanShell or Shell
- Add ElevenLabs Speech toggle
- Karen and Kalita using different ElevenLabs Speech IDs
- ElevenLabs Speech is stored to KSpeech.mp3 instead of KarenSpeech.mp3
- KarenTTSCharacter.txt is deprecated and using KSpeechID1.txt and KSpeechID2.txt instead
- Fix bugs and system improvements

v8.2 https://move2link.co/c24b6e4
- Fix bugs while using more than one MCP directory
- Fix filtering bugs

v8.1 https://move2link.co/50bb7b2
- Perform mathematical calculations via Shell and Java
- Fix bugs and system improvements

v8.0 https://move2link.co/2fdb467
- Support modern MCP version 2026-07-28
- Add a new model gemini-robotics-er-2-preview
- Add a toggle to use new API https://generativelanguage.googleapis.com/v1beta/interactions
- Model input can be set by number
- Name changes applied to history
- Long press Text Chat for Text in Brackets
- Fix bugs
- System and UI improvements

v7.9 https://move2link.co/0e7ef3a
- Auto retry in Create Image if needed
- Latest Camera: Support external storage
- Long press Java Code > Shell
- Fix bugs and system improvements

v7.8 https://move2link.co/d093dac
- Fix bugs and system improvements

v7.7 https://move2link.co/259dfc0
- If link match \*music.youtube.com\*, then it launches YouTube Music app if available with the link
- Add features to change the name of each agent, outside of their personalizations
- Auto mode: AI chooses who will respond between Karen and Kalita, depending on the context of the conversation
- Alternate mode: The responses alternated between Karen and Kalita in a balanced manner, regardless of context
- Tells AI about external storage info
- AI may run Shell even Workspace feature is off
- Rename toggle "Nothing" to "Chat" 
- Fix bugs and system improvements

## Download Tutorial
https://t.me/ryukinotes/97

## Instructions
- In Android 13 and above, enable notification permission manually to get features from notification.
- Long press functions:
  - Voice Chat > Loop/Normal mode
  - Text Chat > Text in Brackets
  - Apps > Current Activity
  - Files > Add/remove files
  - Screenshot > Latest/Auto System/Auto
  - Camera > Rear/Front/Latest
  - Speech > System speech settings
  - Search Song > Lyrics/Chords
  - Continue > with You/without You
  - Stop Speech > Manual force stop system Speech
  - Workspace > View files in the workspace directory
  - MCP Directories > View files in the MCP directories

## Troubleshootings
- If the permissions fail to be allowed, then open the app settings and allow the permissions manually.
- If you can't allow Notification Listener Service or Accessibility Service, try to uninstall the app and reinstall again.
  If the issue still persists, try to search "Restricted Settings" in your Settings app and allow this app there.
  But if you can't find it, then you can allow it via Root access:
  
`su -c appops set reiryuki.karenaiassistant ACCESS_RESTRICTED_SETTINGS allow`
  
  Or just grant the Root access if it's asked in the app and it will run the line above automatically. 
  
  Or run via ADB Shell:
  
`adb shell appops set reiryuki.karenaiassistant ACCESS_RESTRICTED_SETTINGS allow`
  

## Known Issues
- You need to re-set default assistant app (if you are using it) in every device boot. You can grant WRITE_SECURE_SETTINGS permission to fix that.
- If the text output contains 3500 characters or more, Google Speech is not stopping even you have clicked the Stop Speech button. To fix that, you can long press the Stop Speech button to force stop Google Speech manually. If you are Rooted, just grant Root if it's asked, so you don't need to force stop manually.
- If error "javax.net.ssl.SSLPeerUnverifiedException: Hostname lite.duckduckgo.com not verified" occurs, that means it's blocked by your internet provider and you need to use DNS or VPN.
- If error "Queue full for IP:" in Create Image, it's likely the server temporary issue and not the application code error.
- DuckDuckGo Search is sometimes inaccessible because it asks for a captcha if traffic exceeds the limit.

## Support and Bug Report
- Provide KarenError.txt & KarenSave.txt from Karen_AI_Assistant folder
- Provide crash.log also if exist
- If you don't do above, issues will be closed immediately

## Credits and contributors
- https://t.me/androidryukimodsdiscussions
- https://t.me/androidappsportdevelopment

## Sponsors and Donation
https://t.me/ryukinotes/25


