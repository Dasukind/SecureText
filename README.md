# SecureText

Desktop app for encrypting and decrypting text and passwords.
University project: INF 106, Security & Infrastructure, topic I2 - Encryption Program.

![SecureText](docs/screenshots/01-aes-encrypted.png)

## Features

- **AES-256-GCM** - secure encryption with a password. Random salt and nonce every time. Wrong password or changed data gives an error.
- **Caesar Cipher** - shift 1-25, plus a demo that breaks it in a moment.
- **Vigenere Cipher** - keyword cipher. Stronger than Caesar, but still not secure.
- Dark Tkinter interface with Encrypt, Decrypt, Clear and Copy buttons.

Caesar and Vigenere are only for learning. Use AES-256-GCM for real data.

## Run

1. Install Python 3.9+ from python.org (keep "tcl/tk and IDLE" ticked).
2. Install the library:

```
pip install -r requirements.txt
```

3. Start the app:

```
python main.py
```

Or use the one-file version: `python securetext.py`

## How to use

1. Choose an algorithm.
2. Type text, then enter a password (AES, min. 8 characters), a shift (Caesar) or a keyword (Vigenere).
3. Click **Encrypt** or **Decrypt**. Use **Copy result** to copy the output.

## Project files

| File | Purpose |
|------|---------|
| `main.py` | starts the app |
| `encryption.py` | AES-256-GCM |
| `caesar.py` | Caesar cipher and weakness demo |
| `vigenere.py` | Vigenere cipher |
| `interface.py` | Tkinter GUI |
| `securetext.py` | the whole app in one file |
| `tests/` | automated tests |

## Security

- Key is made from the password with PBKDF2-HMAC-SHA256 (600,000 iterations). Passwords are never stored and no key is hardcoded.
- Salt (16 bytes) and nonce (12 bytes) come from `os.urandom()` for every encryption.
- Wrong password and tampered data show the same generic error.

## Tests

```
python -m unittest discover -s tests -t . -v
```

Result: **34 tests, all passed** (AES, wrong password, empty message, special characters and languages, Caesar, Caesar weaknesses, Vigenere).

## Screenshots

| | |
|---|---|
| ![](docs/screenshots/02-aes-decrypted.png) | ![](docs/screenshots/03-wrong-password-error.png) |
| ![](docs/screenshots/04-caesar.png) | ![](docs/screenshots/06-vigenere.png) |

## Tech

Python, Tkinter, `cryptography`

## License

MIT
