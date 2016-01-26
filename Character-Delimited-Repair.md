# **Introduction**
"Big data" occasionally involves handling character delimited files that are structurally inconsistent due to unexpected delimiters and/or new lines. This sometimes results in data loss and data loaders occasionally fail and do NOT load at all: nzloader (Netezza IBM) can load provided a certain number of errors before it rollsback. PostgreSQL loader will only load if the file is entirely well structured ... 
Development teams will be tasked to write repair utilities to address the issue. The only problem is such utilities are tailored to the problem at hand and do not generalize. We have written a general pupose repair utility based on machine-learning constructs.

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