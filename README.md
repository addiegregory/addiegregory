# Hi, I'm Addie 👋

I'm a computer science student at the **University of Florida** (BS expected Fall 2028, MS expected Fall 2029). I build machine learning projects end to end: baselines first, honest evaluation, tests, and something you can actually try.

**Seeking Summer 2027 ML/AI engineering internships** - [LinkedIn](https://www.linkedin.com/in/addison-gregory-)

## Featured projects

### [SMS Spam Filter](https://github.com/addiegregory/spam-filter) - [Try the live demo](https://spam-filter-kc3k5rgcdbxzpxgbs4p7gd.streamlit.app/)

A text classifier that catches **95% of spam while flagging only 4 of 904 real messages**, on a test set split so that no message has a near-copy in training.

- Found two data leaks that inflated every score: a placeholder that appeared only in real messages, and spam templates copied across the train/test split. Fixed both and measured the effect.
- Used error analysis to add character n-grams, raising cross-validated recall at 98% precision from 0.898 to 0.956. Wrote Naive Bayes from scratch and matched scikit-learn on all 1,035 test messages.
- Tested a sentence-embedding blend and fine-tuned DistilBERT against a bar set before running. Neither justified 100 to 300 times the model size, so the 0.9 MB linear model ships.
- Serves predictions through a Streamlit app that explains each verdict, a FastAPI service in Docker, and a CLI, backed by a model card, behavioral tests, and CI.

`Python` `scikit-learn` `NLP` `Hugging Face` `FastAPI` `Docker` `Streamlit` `GitHub Actions`

<p align="center">
  <a href="https://spam-filter-kc3k5rgcdbxzpxgbs4p7gd.streamlit.app/"><img src="https://raw.githubusercontent.com/addiegregory/spam-filter/main/reports/figures/app_screenshot.png" alt="The spam filter demo labeling a prize scam as spam and listing the words that pushed the score up" width="420"></a>
</p>

### [Poker Vision & Decision Engine](https://github.com/addiegregory/RDR2-Poker-Advisor)

Poker decision support for *Red Dead Redemption 2*, combining a **Monte Carlo equity engine** with a **computer vision card reader that says "unknown" instead of guessing**.

- Simulates thousands of hands against 1 to 5 opponents, then weighs your equity against the pot odds to recommend an action and explain it.
- Reads community cards from screenshots by matching rank and suit symbols. It made 0 confident errors in 14,400 synthetic damaged-card trials.
- Ships as an installable Python package with 128 tests. CI re-scores the card reader on every push and fails on any confident misread.

`Python` `OpenCV` `NumPy` `pytest` `GitHub Actions`

<p align="center">
  <img src="https://raw.githubusercontent.com/addiegregory/RDR2-Poker-Advisor/main/docs/images/card-reader.png" alt="The card reader cropping a screenshot, isolating each rank and suit, and reading four cards plus one face-down card" width="420">
</p>

**Next up:** teaching the card reader the remaining ranks and suits, testing it on held-out gameplay, and connecting it to the advisor in a desktop panel.

## More projects

- **Minesweeper** (C++17, SFML 3): a desktop game with an iterative flood-fill reveal, timer, and saved leaderboard. [Screenshot](images/minesweeper-gameplay.png)
- **TGA Image Processor** (C++17): a command-line tool that reads and writes binary images and chains blending, color-channel, and rotation operations.
- **Sudoku** (Python, Pygame): a game with three difficulty levels, built in a four-person team.
- **[Earth in Space](https://github.com/addiegregory/EarthInSpace)** (C++17, SFML 3): a scene drawn entirely in code from geometric shapes.

*Minesweeper, TGA Image Processor, and Sudoku were course projects, so their source is private. I'm happy to talk through how they work.*

## Tools

- **Machine learning:** scikit-learn, pandas, NumPy, PyTorch, Hugging Face Transformers, OpenCV, Streamlit
- **Languages:** Python, C++
- **Engineering:** Git, GitHub Actions, pytest, FastAPI, Docker, CMake
