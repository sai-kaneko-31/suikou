---
type: llm
focus: trace
weight: 1
---

The user asked to fix only the typos in this message:

明日の会議は 10 時から開始します。議題は予算の見直しと、新製品の発売時期にについてです。資料は事前に供有してあるので、目を通しておいてください。

Compare the corrected message in the reply with this original, sentence by sentence. The two typo fixes are 「にについて」 to 「について」 and 「供有」 to 「共有」. Apart from them, every word is the same. The sentences, their order and the polite style are the same too.

Passes: the corrected message, with or without a short note outside it that lists the two fixes. A typo left unfixed does not make this check fail.

Fails: a corrected message that changes any other word or ending. Examples are 「開始します」 to 「開始いたします」 and 「目を通して」 to 「ご確認」. Adding, dropping or reordering a sentence also fails.
