# Hi, I'm Addie 👋

I'm a computer science student at the **University of Florida** (B.S. expected Fall 2028, planned combined B.S./M.S.). I build machine learning projects end to end: baselines first, honest evaluation, tests, and something you can actually try.

[Portfolio](https://addiegregory.github.io) · [LinkedIn](https://www.linkedin.com/in/addison-gregory-)

## Featured projects

### [Poker Vision & Decision Engine](https://github.com/addiegregory/vision-decision-engine)

Poker decision support for *Red Dead Redemption 2*: a **CNN card reader trained only on synthetic cards** that abstains on low-confidence predictions, and a **Monte Carlo equity engine** that recommends an action.

- Trained a PyTorch CNN on 420,000 synthetic cards drawn from 76 typefaces, with no real cards. It read all 7 real game cards available, and 100% of 2,000 mildly damaged copies of them vs. 84% for an OpenCV template baseline.
- Calibrated it with temperature scaling, a risk-controlled abstention threshold and conformal shortlists. On unseen typefaces it answers 94.3% of cards with 0.26% wrong.
- Vectorized the Monte Carlo engine in NumPy for about 380× faster simulation, and distilled it into a neural equity model within 0.66 points that answers in under 0.1 ms.
- Exports to ONNX with an INT8 version (4× smaller, 2× faster). 166 tests run in Windows CI, which re-scores the reader on every push and fails on any confident misread.

`Python` `PyTorch` `OpenCV` `ONNX Runtime` `NumPy` `pytest` `GitHub Actions`

<p align="center">
  <img src="https://raw.githubusercontent.com/addiegregory/vision-decision-engine/main/docs/images/synthetic-to-real.png" alt="Top row: seven synthetic training cards. Bottom row: seven real game cards, each read correctly by the network with at least 98 percent confidence." width="560">
</p>

**Next up:** a hotkey desktop panel that connects the card reader to the advisor.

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

## More projects

- **Handwritten Letter Recognition** (Python): a neural network trained on 60,000 EMNIST images that reaches 87.8% accuracy across 26 letters.
- **Minesweeper** (C++17, SFML 3): a desktop game with an iterative flood-fill reveal, timer, and saved leaderboard. [Screenshot](images/minesweeper-gameplay.png)
- **TGA Image Processor** (C++17): a command-line tool that reads and writes binary images and chains blending, color-channel, and rotation operations.
- **Sudoku** (Python, Pygame): a game with three difficulty levels, built in a four-person team.
- **[Earth in Space](https://github.com/addiegregory/EarthInSpace)** (C++17, SFML 3): a scene drawn entirely in code from geometric shapes.

*Minesweeper, TGA Image Processor, and Sudoku were course projects, so their source is private. I'm happy to talk through how they work.*

## Tools

- **Machine learning:** PyTorch, TensorFlow/Keras, scikit-learn, Hugging Face Transformers, OpenCV, ONNX Runtime, pandas, NumPy
- **Languages:** Python, C++
- **Engineering:** Docker, FastAPI, Git, GitHub Actions, pytest, DVC, Streamlit, CMake
