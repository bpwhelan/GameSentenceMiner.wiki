## When mining from history, my Sentence, Screenshot, and Sentence Audio do not match what I mined.

If they are instead of the latest line, this is probably due to your Yomitan using `{clipboard-text}` as sentence. I recommend using `{sentence}` or `{cloze-prefix}<b>{cloze-body}</b>{cloze-suffix}` to grab the correct sentence.