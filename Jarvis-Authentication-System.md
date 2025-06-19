# 🔐 Jarvis Authentication System!

Welcome to the authentication setup guide for Jarvis AI Assistant.

This guide will help you implement secure user login using Streamlit’s built-in authentication system and an identity provider such as Google.

[![Jarvis Youtube Series](https://github.com/user-attachments/assets/9c33f7d2-485f-4c08-aba7-2476ff8ef1da)](https://youtu.be/Tdh0jLpPawM?si=SYlxUeIp0tLd_2XC)

***

The streamlit-authentication system is used to authorize the user. [Link](https://docs.streamlit.io/develop/concepts/connections/authentication)

To authorize the user, we need an identity provider like google, microsoft, github, linkedin, etc.

### What is the requirement of identity provider?

An Identity Provider (IdP) manages and verifies user identities. It plays a crucial role in Single Sign-On (SSO) by:
- Authenticating users
- Issuing tokens to grant access to applications
- Enhancing security and simplifying session management

> Think of it as a **trusted bridge between the client and the server**.

### Streamlit Authentication API Overview

Streamlit offers a simple API for handling authentication:
| Command | Description |
|---------|-------------|
| `st.login('google')` | Starts login using the specified identity provider. |
| `st.user` | A dict-like object for accessing the user information. |
| `st.logout()` | Logout the user and resets their session. |

> In Jarvis, **Google** is used as the default provider.

***

## Getting Google OAuth Credentials

1. Add This to `.streamlit/secrets.toml`
```toml
[auth]
redirect_uri = "http://localhost:8501/oauth2callback"
cookie_secret = "xxx"

[auth.google]
client_id = "xxx"
client_secret = "xxx"
server_metadata_url = "https://accounts.google.com/.well-known/openid-configuration"
```

2. `redirect_uri` is a url where the auth provider will redirect the user. Don't forget to write the suffix `/oauth2callback` in the url. For production url, update the url accordingly.

3. `cookie_secret` is a cryptographic key used by a web server to sign and verify session cookies. It's a crucial component for maintaining user authentication and session management.

4. Go through the google cloud console and [create a new project](https://console.cloud.google.com/projectcreate) on there.
[![image](https://github.com/user-attachments/assets/7a8cbe78-4362-4907-b305-31307dcd16ee)](https://console.cloud.google.com/projectcreate)

5. Go to [google clients](https://console.cloud.google.com/auth/clients) to create the oauth credentials
[![image](https://github.com/user-attachments/assets/43185adb-d54b-4856-849b-b9529c49e239)](https://console.cloud.google.com/auth/clients)

6. Click on Create client.
7. Select the `Web application` to be application type.
![image](https://github.com/user-attachments/assets/4d17d976-5c91-47e8-a558-b5898fe2acc8)

8. Give your client a random name or chosen one.
![image](https://github.com/user-attachments/assets/ddfe4aa4-1d16-4e73-b0d4-1480edb33492)

9. Add your authorized URL to redirect the user on successful authorization.
![image](https://github.com/user-attachments/assets/006c25a7-8a1d-43cb-94ce-f6e6cb8c2954)

  > Don't forget to add your production URL, if using your application in production.

10. Click on create and save your Client ID & Client Secret or you can download it later.
![brave_screenshot_console cloud google com](https://github.com/user-attachments/assets/ba951755-19db-42ce-805e-c33bddf372d0)

***

Add all those credentials in your secrets.toml file inside `.streamlit` folder.

Below a small implementation of using your authentication system using python,

```py
import streamlit as st

if st.user and not st.user.is_logged_in:
    st.markdown("# Login Required")
    if st.button("Log in with Google"):
        st.login("google")

else:
    st.markdown(f"# Welcome, {st.user.name}!")
    st.image(st.user.picture, caption="User Profile Picture")
    if st.button("Log out"):
        st.logout()
```

### Final Tips
- Always secure your secrets — never commit them to Git!
- Redirect URI must match exactly in both your code and Google settings
- In production, use `https://your-domain.com/oauth2callback`
