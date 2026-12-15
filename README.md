# InstagramUserLeecher

A lightweight Python CLI tool for collecting the follower usernames of a target Instagram profile and saving them to `Followers.txt`.

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white)
![Instaloader](https://img.shields.io/badge/instaloader-4.9.6-E4405F?logo=instagram&logoColor=white)
![License](https://img.shields.io/badge/License-GPL--3.0-green)

## Features

- **Interactive CLI**: Colored terminal prompts (`colorama`) for your Instagram credentials and target account.
- **Input Validation**: Validates Instagram username format (`^(?!.*\.\.)(?!.*\.$)[^\W][\w.]{0,29}$`) for both login and target accounts, and requires passwords to be at least 8 characters.
- **Follower Extraction**: Authenticates via `instaloader` and iterates through the target profile's followers (`Profile.get_followers()`).
- **Real-time Output**: Prints each follower's username to the console and appends it line-by-line to `Followers.txt`.
- **Built-in Rate Limiting**: Automatically pauses for **30 seconds** every 100 followers and **3,600 seconds (1 hour)** every 8,000 followers to reduce the risk of rate limits or bans.

## Tech Stack

- **Python 3**
- [`instaloader`](https://pypi.org/project/instaloader/) (`4.9.6`) — Instagram authentication and profile/follower scraping
- [`colorama`](https://pypi.org/project/colorama/) (`0.4.6`) — Cross-platform colored terminal output

## Project Structure

```text
InstagramUserLeecher/
├── main.py            # CLI entrypoint, input prompts, and validation
├── Leacher.py         # Instaloader login, follower extraction, rate limiting, and file output
├── requirements.txt   # Python dependencies
├── LICENSE            # GNU General Public License v3.0
└── README.md          # Project documentation
```

## Getting Started

1. **Clone the repository:**

   ```bash
   git clone https://github.com/Arbabpouri/InstagramUserLeecher.git
   cd InstagramUserLeecher
   ```

2. **Install dependencies:**

   ```bash
   pip install -r requirements.txt
   ```

## Configuration

No `.env` or external configuration file is required. Credentials and the target username are provided interactively at runtime.

Runtime defaults defined in [`Leacher.py`](Leacher.py):

| Setting | Value | Description |
| --- | --- | --- |
| Output file | `Followers.txt` | Appends one follower username per line (`a+` mode) |
| Short cooldown | `30` seconds | Triggered after every `100` followers |
| Long cooldown | `3600` seconds (1 hour) | Triggered after every `8000` followers |

## Usage

Run the script from the project root:

```bash
python main.py
```

Enter the requested values when prompted:

1. **`Username :`** — Your Instagram account username.
2. **`Password :`** — Your Instagram account password (at least 8 characters).
3. **`Target Username :`** — The Instagram username whose followers you want to collect.

Extracted usernames will be displayed in the terminal and saved to `Followers.txt` in the current directory.

## License

This project is licensed under the GNU General Public License v3.0 — see the [LICENSE](LICENSE) file for details.
