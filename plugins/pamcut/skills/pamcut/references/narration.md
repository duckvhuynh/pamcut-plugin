Narration (voice-over script and captions; the user generates the voice in the editor)
Write the script first: one or two short sentences per scene (a place, a leg of the route, a fact), about 2-3 words a second when read, in the language of the video. Plain spoken words: no lists, links or emoji. Keep each sentence under about 20 words so captions fit on two lines.
1. catalog_list kind voice (group "vi" or "en"): items with engine and voiceId. Pick the voice by the script's language: engine vieneu for Vietnamese, kokoro for English.
2. document_patch addNarration: exactly one of script (plain text) or srt (cues at fixed times); voice {engine, id} picked in step 1; style natural, news or story; speed 0.7-1.5. This creates text only, no audio yet; the video grows to fit.
   captions.mode is one of:
   - off: no captions.
   - sentence: the whole sentence at once. Best for horizontal 16:9 videos.
   - karaoke (default): the sentence, with the words read so far tinted. Best for vertical 9:16 videos.
   - highlight: the sentence, with only the word being read tinted.
   - reveal: words appear as they are read.
   - word: only the word being read, one at a time. For short, punchy videos.
   Keep captions clear of titles and route labels: move captions.rect (0-1 of the frame, for example the lower third) or the other text.
3. This server does not generate the audio. Tell the user to open the editorUrl, select the narration layer and generate the voice in its narration panel; the video grows to fit the voice. You do not get sentence times here, so space camera moves and text over the script at about 2-3 words a second, and tell the user to check the timing after generating the voice.
4. To change the narration use updateNarration (text via script or srt, voice, style, speed, captions). Changed text drops its audio: the user generates it again in the editor.
Error codes are in [operations.md](operations.md).
