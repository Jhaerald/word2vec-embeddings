# Building Word2Vec From Scratch

On the road to becoming an AI engineer. This is my first Word2Vec model, trained from scratch on 53 Nigerian sentences.

I started with zero knowledge of embeddings. I ended with a model that understands that `striker` is close to `keeper`, and `data` is close to `airtime`.

## What I Built

A Word2Vec model that learns meaning just from context. No dictionary, no labels.

Corpus topics:
- **Topic 1: Football / Sports** - striker, keeper, coach, match, goal, fans, stadium, pitch, team, penalty
- **Topic 2: School / Education** - teacher, principal, students, exam, classroom, mathematics, biology, chemistry, textbooks, homework
- **Topic 3: Phone / Network / Telecom** - phone, data, airtime, network, charger, battery, recharge, bundle, mtn, glo, airtel

## Results

After training, the model learned:
striker -> keeper, coach, goal
data -> airtime, bundle, recharge
teacher -> students, principal, exam


Similar meaning = similar numbers. That is embeddings.

## Tech Stack

- Python 3.14
- Gensim - Word2Vec
- Jupyter Notebook / VS Code
- NumPy - for vector maths and cosine similarity

## Model Parameters

```python
model = Word2Vec(
    sentences=corpus,
    vector_size=50,
    window=3,
    min_count=1,
    sg=1,
    epochs=200,
    seed=42,
    workers=1
)
```
## Project structure
.
├── Word_2_vec.ipynb   # Main notebook - training + search
├── train.py           # Training script
├── ss_1.png           # Screenshots
├── ss_2.png
├── ss_3.png
├── ss_4.png
├── ss_5.png
└── README.md