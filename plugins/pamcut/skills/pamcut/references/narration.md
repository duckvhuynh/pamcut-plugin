Narration (text-to-speech voice-over with captions)
Write the script first: one or two short sentences per scene (a place, a leg of the route, a fact), about 2-3 words a second when read, in the language of the video. Plain spoken words: no lists, links or emoji. Keep each sentence under about 20 words so captions fit on two lines.
1. narration_voices (filter by lang "vi" or "en"): voices {engine, id, ...} and chars {usedToday, dailyLimit, remaining, resetsAt} for today. Pick the voice by the script's language: engine vieneu for Vietnamese, kokoro for English. Every generated character counts: check chars.remaining before a long script and tell the user if it will not fit.
2. document_patch addNarration: exactly one of script (plain text) or srt (cues at fixed times); voice {engine, id} from narration_voices; style natural, news or story; speed 0.7-1.5. This creates text only, no audio yet; the video grows to fit.
   captions.mode is one of:
   - off: no captions.
   - sentence: the whole sentence at once. Best for horizontal 16:9 videos.
   - karaoke (default): the sentence, with the words read so far tinted. Best for vertical 9:16 videos.
   - highlight: the sentence, with only the word being read tinted.
   - reveal: words appear as they are read.
   - word: only the word being read, one at a time. For short, punchy videos.
   Keep captions clear of titles and route labels: move captions.rect (0-1 of the frame, for example the lower third) or the other text.
3. narration_generate (projectId, layerId, baseRevision): synthesises the audio. One generation runs at a time per user. It waits up to about 45 s; a longer script returns narrationJobId, then poll narration_get with it (wait retryAfterSeconds between calls). Only sentences whose text, voice or speed changed are synthesised again; the video duration extends automatically.
   The result gives segments [{segmentId, text, startSeconds, endSeconds, words?}], one per sentence, in video seconds. Use them to fit the picture to the voice (frames = seconds x 30, rounded):
   - Camera: put the setCameraKeyframe or applyCameraPreset that reveals a place at the startSeconds of the sentence that names it, and let it run to endSeconds.
   - Text: start a title or label at the sentence's start and end it at the end of the sentence (or of the scene).
   - Route stops: when the route pauses at a place (route.journey.stops[], holdFrames), make the stop cover the sentence about that place.
   stopped in the result means the voice service stopped (quota, busy, unavailable) after the finished sentences were saved: tell the user, then call narration_generate again after stopped.retryAfterSeconds for the rest (a short wait, about 30 s, for an outage; until the UTC daily reset when the daily capacity or quota is used up).
4. To change the narration use updateNarration (text via script or srt, voice, style, speed, captions). Changed text drops its audio; run narration_generate again, then re-time the camera and text to the new segments.
Error codes of both tools are in topic "operations".
