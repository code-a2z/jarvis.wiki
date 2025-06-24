# 🗣 Advice - Program

The **Advice Program** in Jarvis fetches and displays **random motivational or humorous advice** using a public API. It’s a fun and thoughtful feature that adds personality to the AI assistant.

### API Overview
We're using the free **[Advice Slip JSON API](https://api.adviceslip.com/)** — a lightweight service that delivers quick, random advice in JSON format.

> ⚡ **Fast & simple:** Perfect for interactive interfaces like Streamlit.

![image](https://github.com/user-attachments/assets/daaa3398-1453-441f-b1ad-c588a67ac636)

### Endpoint Used

This api consists of different end-points with explanations. You can explore it [here](https://api.adviceslip.com/).

| Endpoint  | Response Preview | Description |
|-----------|----------|----------|
| `/advice` | `{`<br>`  "slip": {`<br>`    "id": 17,`<br>`    "advice": "Sometimes it's best to ignore other people's advice."`<br>`  }`<br>`}` | Returns a random advice slip as a [slip object](https://api.adviceslip.com/#object-slip). |

> A new random advice is returned on every request — perfect for dynamic experiences like Jarvis.

***

### Quick Test in Python

> You can quickly fetch an advice using this minimal code

```py
import requests

res = requests.get("https://api.adviceslip.com/advice").json()
advice_text = res['slip']['advice']
print(advice_text)
```

### Jarvis Integration: Streamlit App

The following code shows how the Advice Program is implemented in Jarvis using **Streamlit**

```py
import streamlit as st
import requests

def advice():
  res = requests.get("https://api.adviceslip.com/advice").json()
  advice_text = res['slip']['advice']
  st.markdown(f"#### 💡 **{advice_text}**")

  if st.button("🔄 Reload Advice"):
    st.session_state['reload_advice'] = not st.session_state.get('reload_advice', False)
```

![image](https://github.com/user-attachments/assets/e3d43262-df3f-4cba-936b-66e266eb833c)


### What’s Happening?
- `st.markdown(...)`: Displays the advice text with an emoji and markdown styling.
- `st.button(...)`: Adds a "Reload Advice" button to refresh the quote.
- `st.session_state`: A lightweight trick to force Streamlit to re-run the function and pull a new quote without refreshing the entire app.
