# AI Essay Judge

**Can a language model score scholarship essays like a person?**

## What it is

A study of how closely large language models agree with a human reader when they score essays for authenticity, financial need and motivation. I built it for CS 501R, a large language models course at Brigham Young University.

## The problem it solves

Scholarship teams read hundreds of essays, and tired readers are not always consistent. An AI reader could help, but only if it is fair and close to human judgment. This project measures that before anyone trusts it.

## How it works

1. A rubric defines what a score of 1 to 5 means for each quality.
2. 17,307 public essays are filtered down to 427 that read like personal stories.
3. A person scores a small set, with an AI suggestion shown beside each essay.
4. GPT-4o mini scores the same essays using three different prompts: a simple one, one with the full rubric, and one that asks for reasoning first.
5. The AI scores are compared with the human scores, and GPT-4o is compared with GPT-4o mini.
6. Extra tests check whether long essays get higher scores, and whether empty, repetitive or nonsense essays can fool the model.

## What you need

- **Notebook:** Google Colab, or Jupyter with Python 3.10 or newer
- **Libraries:** openai, pandas, scikit-learn and NLTK
- **Data:** a free Kaggle account, for the Automated Essay Scoring 2.0 data set
- **AI access:** an OpenAI API key, which costs a small amount to use
- **Time:** about an hour to score essays by hand

## Build it yourself

1. Open the notebook in Colab.
2. Add your OpenAI key to Colab Secrets. Never paste a key into a cell.
3. Join the Kaggle competition and download the data.
4. Run the notebook in order. Each phase explains its goal before the code.
5. Score the essays yourself when asked. Do it before looking at the AI suggestion if you want a fairer test.
6. Compare your results with mine below.

## What I found

On 21 hand-labeled essays, the model was off by 0.71 points on average. It was closest on authenticity (0.33) and furthest on motivation (0.95).

## Limits

Twenty-one essays is a small sample, one person did the scoring, and that person could see the AI suggestion. The results are early evidence, not a final answer.

## The notebook

`AI Judge.ipynb` has 15 phases: defining the problem, writing the rubric, designing and loading the data, cleaning, labeling, checking the labels, scoring with AI, comparing prompts, simple baselines, the final comparison, bias, robustness, comparing two models, and studying the errors.

---

More of my work: [ebenezermensah.com](https://ebenezermensah.com/projects/)
