
# SignTalk AI

SignTalk AI is a real-time American Sign Language (ASL) fingerspelling assistant. It uses a webcam to recognize hand signs, converts them into text, corrects possible mistakes, and allows users to interact with an AI assistant.

The project is implemented in a Jupyter notebook and runs on Kaggle Notebooks.

## Features

- Recognize ASL hand signs in real time using a webcam.
- Detect hand landmarks with MediaPipe.
- Convert recognized signs into text, with `SPACE` and `DELETE` support.
- Display prediction confidence.
- Correct recognized text and suggest alternatives using Groq LLM.
- Chat with an AI assistant while maintaining conversation history.
- Reset the current sentence or conversation.

## Screenshots

**Text Correction**

<img src="correct.png" alt="Text correction" width="700">

**AI Conversation**

<img src="talk.png" alt="AI conversation" width="700">

**Reset Conversation**

<img src="reset.png" alt="Reset conversation" width="700">

## Tech stack

- Python
- MediaPipe
- TensorFlow / Keras
- OpenCV
- NumPy
- Gradio
- Groq API

## Requirements

- [ASL Alphabet Dataset](https://www.kaggle.com/datasets/grassknoted/asl-alphabet)
- Your own labeled hand-sign images (personal dataset).
- A Groq API key.
- A Kaggle account.

## How to run

1. Open [Kaggle](https://www.kaggle.com/) and create a new notebook.
2. Upload `sign-language-llm.ipynb`.
3. Attach the ASL Alphabet dataset and your personal image dataset using **Add Input**.
4. Add your Groq API key in **Add-ons → Secrets** with the name `GROQ_API_KEY`.
5. Enable Internet and select a GPU accelerator if available.
6. Run all notebook cells in order.
7. Open the generated Gradio link and allow webcam access.

**Note:** Update the dataset paths (`TRAIN_DIR` and `MY_DIR`) in the notebook if necessary. The project recognizes static fingerspelling signs, not complete sign-language sentences.

## Author

**Rahma Jerbi**

[GitHub](https://github.com/rjerbi) | [LinkedIn](https://www.linkedin.com/in/rahma-jerbi-09375b447/)
