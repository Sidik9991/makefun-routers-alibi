# The Router's Alibi

[![make.fun](https://img.shields.io/badge/make.fun-bounty-blue)](https://make.fun/bounty/u-adzinsyariif-the-router-s-alibi-28df300e)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Node 22](https://img.shields.io/badge/Node-22-green.svg)](https://nodejs.org/)

One funny line, 140 characters or fewer, spoken in the voice of a WiFi router
giving its excuse for dropping the connection at the worst possible moment —
a job interview, the second the interviewer smiled.

> I dropped the call the second your interviewer smiled. My antenna gets stage fright. This is its third relapse.

111 characters. Built for the [make.fun](https://make.fun) bounty
[The Router's Alibi](https://make.fun/bounty/u-adzinsyariif-the-router-s-alibi-28df300e).

## Run

```sh
node main.ts
# writes /output/entry.txt
```

No dependencies, Node 22. Deterministic: the same line every run.
The program re-scores its drafted candidates against the judge's five
criteria at runtime and refuses to ship a line that fails criterion 1
(the router's excuse for the drop).
