# Assignments Writer App

> A Streamlit web app that drafts text on any title using the OpenAI API.

Type a title, click **write**, and the app sends it to `gpt-3.5-turbo` and shows the reply.

## Files

- `main.py` - the whole application
- `Screenshot 2024-03-01 005412.png`, `Screenshot 2024-03-01 005644.png` - app screenshots

## Getting started

```bash
git clone https://github.com/DURKESH-KUMAR/Assignments-Writer-APP-chatgpt.git
cd Assignments-Writer-APP-chatgpt
```

1. Install the dependencies. The code uses the older OpenAI interface, so the version matters:
   ```bash
   pip install streamlit "openai<1.0"
   ```
2. Set your own OpenAI API key in `main.py`, and do not commit it.
3. Run the app:
   ```bash
   streamlit run main.py
   ```

## Author

**Durkesh Kumar S** - [GitHub](https://github.com/DURKESH-KUMAR) | [LinkedIn](https://www.linkedin.com/in/durkeshkumar)
