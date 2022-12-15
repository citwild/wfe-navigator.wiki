# Timeline
## Min/max time range
## Files with overlapping timestamps
When 2 or more files overlap in the same stream, the **file with the earliest start time takes precedence** and would continue playing until the file ends. This behavior will result in skipping the beginning of the overlap files. To fix this issue, the user can edit the timestamps in the database and reload the WFE-Navigator. 

# Media 
## Audio controls
The audio is controlled using the native [Web Audio API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Audio_API). The AudioContext output is created at the root component level. Each media component added is an additional channel that passes through the gain node and panner node to connect to the audio source, which resides in the component with the media player. 

This [web audio playground](https://webaudioplayground.appspot.com/) is a very helpful visual demo of this API.
