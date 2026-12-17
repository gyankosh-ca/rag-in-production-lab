# RAG in Production: lab

The lab notebook and sample data for **RAG in Production: An End-to-End Enterprise Solution**, a Gyankosh Academy course.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/gyankosh-ca/rag-in-production-lab/blob/main/Lab.ipynb)

## Run it

1. Click **Open in Colab** above. Sign in with a Google account if asked.
2. To keep your changes, click **Copy to Drive** in the toolbar and work in that copy. Without it, your edits are lost when you close the tab. If you prefer GitHub, use **File → Save a copy in GitHub** and choose a repository of your own.
3. Run the two setup cells at the top, in order. The first copies this repository into Colab (the sample documents, the database and the saved results) and installs the pinned packages.
4. Work down the notebook. Every model step uses saved results, so no API key is needed. To run them live, add `OPENAI_API_KEY` under Colab's **Secrets** (the key icon in the left sidebar) and set `LIVE = True` in the setup cell.

Colab resets the runtime after a while without use. Run the setup cells again when it does.

## Run it on your own computer

Colab is the easier choice. To run the lab locally instead:

1. Install [Git](https://git-scm.com/downloads) and [uv](https://docs.astral.sh/uv/getting-started/installation/). uv is a free tool that sets up Python and the packages for you.
2. In a terminal, download the lab and open its folder:

   ```
   git clone https://github.com/gyankosh-ca/rag-in-production-lab
   cd rag-in-production-lab
   ```

3. Open the notebook. The first time, this downloads Python 3.12 and the packages. If the download stops with an error, run the command again.

   ```
   uv run --python 3.12 --with-requirements requirements.txt --with jupyterlab jupyter lab Lab.ipynb
   ```

4. **Skip the first setup cell**: it is only for Colab. Run everything after it, in order.

To run the model calls live, set `OPENAI_API_KEY` as an environment variable before step 3, and set `LIVE = True` in the second setup cell.

## What's here

| Path | What it is |
|---|---|
| `Lab.ipynb` | The session's code, in order, with each module's reading notes |
| `data/docs/` | Brightwell Appliances' documents: product manuals (PDF), warranty and returns policies, service bulletins, customer reviews |
| `data/brightwell.db` | The parts-and-orders database (SQLite) |
| `data/test_set.json` | Test questions with known answers |
| `data/results/` | Saved model replies and evaluation scores, so the notebook runs without a key |
| `requirements.txt` | The package versions the course was tested with |

Brightwell Appliances is fictional. Every document was written for this course.
