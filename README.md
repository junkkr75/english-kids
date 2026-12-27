# English Kids

Playful English lessons for kids ages 4–12: listen, point, say, trace
letters, spell and play games with the words you learned. 70 lessons
Pre-A1 to B1 plus letters woven into the path, multiple student
profiles, review queue so hard words are never lost, and a never-stuck
design (hints, reveal, tap the answer to continue).

Static site, no build step. Word pictures are inlined in `images.js`
(resized WebP data URIs). The recorded Giddy voice ships as one
`voice-pack.mp3` (853 concatenated atomic clips) indexed by
`voice-index.js`, with `compositions.json` mapping every spoken
string to a clip sequence; device TTS is the fallback.
Progress is saved on-device (localStorage) per student.
