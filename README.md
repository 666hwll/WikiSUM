# WikiSUM - portable Wikireader
Summarize Wikipedia Articles and ask the original with AI.
[![forthebadge made-with-python](http://ForTheBadge.com/images/badges/made-with-python.svg)](https://www.python.org/)
- This uses two specialised models for summarization and question answering - using the huggingface library.
- It works portable, as it only needs an active internet connection first to download the models and later on to get the articles.
- The garbage collector is used manually here - mostly to speed up the inference when i first started development with version 3.11.
![look of wikisum](https://github.com/666hwll/WikiSUM/blob/a6de298ea21bca61d652b9dc5e0cd71ff1af8c56/images/wikisum-gui.png)
[![forthebadge made-with-python](http://ForTheBadge.com/images/badges/made-with-python.svg)](https://www.python.org/)

## UPDATE:
- Migrated to python 3.12 and uv.
- Switched to google cloud tts because suno takes up too many resources to remain portable.
