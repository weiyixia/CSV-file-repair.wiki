# **Introduction**
Anyone that is in the "Big data" arena understands the issues around having a character delimited file that are structurally inconsistent due to unexpected delimiters and/or new lines. As such this sometimes results in data loss and data loader will reject such files. Development teams will be tasked to write a custom parser to handle the issue, the only problem is that such parsers are not extensible.

**Proposed Solution: Learning Component**

I propose adding a learning component that would implement approaches found in statistics & [probability theory](https://en.wikipedia.org/wiki/Probability_distribution) and [machine learning](https://en.wikipedia.org/wiki/Machine_learning) approaches such as [anomaly detection](https://en.wikipedia.org/wiki/Anomaly_detection) and heuristic (among other things). With great care in making both the approach simple & accessible such a learning component is capable of uncovering:

* Appropriate structures of any character delimited file
* Broken records and group them by the "type of damage"
* Appropriate strategy for records that have been flagged as broken

CAVEAT:
* The proposed solution is a probablistic approach this means there will be errors in assessment and marginal cases might not be accounted for. 
* The fundamental tradeoff here is quickly repair files, that being said it does NOT perform an exhaustive assessment of the file

**Getting Started**
* clone this repository
`git clone https://github.com/weiyixia/CSV-file-repair`
* Install dependencies numpy or run sh required.sh