# Timeline
## Min/max time range
## Files with overlapping timestamps
When 2 or more files overlap in the same stream, the **file with the earliest start time takes precedence** and would continue playing until the file ends. This behavior will result in skipping the beginning of the overlap files. To fix this issue, the user can edit the timestamps in the database and reload the WFE-Navigator. 

# Media 
## Audio controls
The audio is controlled using the native [Web Audio API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Audio_API). The AudioContext output is created at the root component level, where every audio channel will converge to. Each media component added is an additional channel that passes through its own gain node and panner node to connect to the audio source, which resides in the component with a media player. 

This [web audio playground](https://webaudioplayground.appspot.com/) is a very helpful visual demo of this API.

# Query Builder
## Case-sensitivity
SQLite is case-sensitive by default. We can usually use `COLLATE NOCASE` after each condition statement to make a case-insensitive query, but with the use of query builder, this is not viable. [React Query Builder](https://react-querybuilder.js.org/) comes with a set of [operators available by default](https://react-querybuilder.js.org/docs/api/querybuilder#operators). The following are some pointers of what they are equivalent to:
```
contains            : LIKE '%value%'
beginsWith          : LIKE 'value%'
endsWith            : LIKE '%value'
doesNotContain      : NOT LIKE '%value%'
doesNotBeginWith    : NOT LIKE 'value%'
doesNotEndWith      : NOT LIKE '%value'
in                  : IN ('value1', 'value2')
notIn               : NOT IN ('value1', 'value2')
between             : BETWEEN 'value1' AND 'value2'         // takes only 2 values
notBetween          : NOT BETWEEN 'value1' AND 'value2'     // takes only 2 values
```

## Add/Remove streams to timeline view
