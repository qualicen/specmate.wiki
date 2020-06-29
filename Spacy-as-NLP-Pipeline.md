Specmate can use spacy as an NLP backend via a REST API.

To enable the spacy backend, perform the following steps:
1. Obtain a running spacy REST api, e.g. as [described here](https://github.com/jgontrum/spacy-api-docker)
2. Add the following lines to your specmate config (adapt URL and used model to your setting)
  * nlp.spacy.url = http://127.0.0.1:80
  * nlp.spacy.model = en_core_web_lg
3. Run specmate