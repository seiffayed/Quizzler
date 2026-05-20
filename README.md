# Quizzler - Trivia Quiz App

![Python](https://img.shields.io/badge/Python-3.x-blue?style=for-the-badge&logo=python)
![Tkinter](https://img.shields.io/badge/GUI-Tkinter-green?style=for-the-badge)
![Requests](https://img.shields.io/badge/API-Requests-orange?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-lightgrey?style=for-the-badge)

Quizzler is a dynamic True/False trivia desktop application built in Python using Tkinter. It fetches live computer science questions dynamically via the Open Trivia Database (OpenTDB) API. Test your knowledge, get instant visual feedback, and see your final score at the end of the quiz!

## 📸 Screenshots

<table align="center">
  <tr>
    <td align="center"><b>Question View</b><br><img src="assets/screenshots/question-view.png" alt="Question View" width="350"></td>
    <td align="center"><b>End of Quiz</b><br><img src="assets/screenshots/end-of-quiz.png" alt="End of Quiz" width="350"></td>
  </tr>
  <tr>
    <td align="center"><b>Correct Answer</b><br><img src="assets/screenshots/correct-answer.png" alt="Correct Answer" width="350"></td>
    <td align="center"><b>Incorrect Answer</b><br><img src="assets/screenshots/wrong-answer.png" alt="Incorrect Answer" width="350"></td>
  </tr>
</table>

## ✨ Features

- Fetches 10 random True/False computer science questions from the [Open Trivia Database (OpenTDB) API](https://opentdb.com/).
- Clean and interactive user interface built with Tkinter.
- Keeps track of your current score as you play.
- Provides instant visual feedback: the card turns **Green** for a correct answer and **Red** for an incorrect one.
- Automatically handles HTML character unescaping for accurate question display.
- Displays a final score and disables the buttons when the quiz is complete.

## 🛠️ Tech Stack

- **Python** - Core programming language
- **Tkinter** - Built-in GUI library for the interface
- **Requests** - For making HTTP requests to the OpenTDB API
- **html module** - For unescaping HTML entities in the questions

## ⚙️ How It Works

1. On startup, the app makes an API call to OpenTDB to fetch 10 boolean (True/False) questions from the Computer Science category.
2. The first question is displayed on the screen, along with your current score (starting at 0).
3. Click the **✔️ True** or **❌ False** button to submit your answer.
4. The background of the question card will briefly turn green if you were right, or red if you were wrong.
5. After 1 second, the next question automatically appears.
6. Once all 10 questions have been answered, a final score message is displayed and the buttons are disabled.

## 📦 Installation

### 1. Clone the Repository

```bash
git clone https://github.com/seiffayed/Quizzler.git
cd Quizzler
```

### 2. Install Requirements

Tkinter is included with most Python installations, but the `requests` library must be installed manually.

```bash
pip install requests
```

### 3. Run the App

```bash
python main.py
```

## 📁 Project Structure

```text
Quizzler/
|-- assets/
|   `-- screenshots/
|       |-- question-view.png
|       |-- correct-answer.png
|       |-- wrong-answer.png
|       `-- end-of-quiz.png
|-- images/
|   |-- false.png
|   `-- true.png
|-- data.py
|-- main.py
|-- question_model.py
|-- quiz_brain.py
|-- ui.py
|-- README.md
`-- LICENSE
```

## 🎓 Credits

This project is part of the **100 Days of Code: The Complete Python Pro Bootcamp** learning path. The questions are provided by the [Open Trivia Database API](https://opentdb.com/).

## 📄 License

This project is licensed under the MIT License. See the `LICENSE` file for details.

## 🙌 Author

Built by **SeiF Fayed** as a Python project to practice API integration, object-oriented programming (OOP), and Tkinter GUI development.
