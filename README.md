# VoiceMFA

A voice authentication prototype built with **FastAPI** and **AWS**. Users sign up with a username and password, enrol a voice sample, and must pass a voice check on later logins before reaching protected pages.

- **DynamoDB** stores user records (username and bcrypt password hash).
- **S3** stores each user's voice recordings in a per-user bucket (via **Boto3**).
- **Resemblyzer** turns recordings into speaker embeddings and compares them.
- **Signed sessions** with two separate scopes track which checks a user has passed.

> **Status:** proof of concept / learning project. It demonstrates the full flow end to end but is not production-ready. See [Limitations and future work](#limitations-and-future-work).

---

## How it works

Authentication is split into two stages, and each stage unlocks a scope on the session:

| Stage | How it's passed | Scope granted |
| --- | --- | --- |
| 1. Password | Username and password checked against the bcrypt hash in DynamoDB | `password` |
| 2. Voice | A fresh recording is compared against the enrolled sample | `voice` |

```
Sign up ──► Log in (password) ──► scope: password
                    │
        ┌───────────┴────────────┐
   no voice enrolled         voice enrolled
        │                        │
        ▼                        ▼
     /record                  /compare
  (enrol voice,          (record new sample)
   stored in S3)                 │
                        similarity vs enrolled
                        ┌────────┴─────────┐
                    score < 0.8        score ≥ 0.8
                        │                  │
              session cleared,       scope: voice
              back to /login               │
                                           ▼
                                      /verified
```

1. **Sign up** – the username is lowercased and validated, the password is hashed with bcrypt, and the record is written to DynamoDB with a conditional write so an existing username can never be overwritten.
2. **Log in** – the password is checked with `bcrypt.checkpw`. On success the session is cleared and re-populated with the username and the `password` flag. Users who already have a bucket go to `/compare`, new users go to `/record`.
3. **Enrol (`/record`)** – the server records a 10 second sample and uploads it to `s3://<prefix>-<username>/real/real.wav`. The bucket is created on first use. If a voice is already enrolled, re-recording is only allowed once the user has passed the voice check in the current session, so someone who only knows the password cannot replace the enrolled voice.
4. **Verify (`/compare`)** – a new sample is recorded and uploaded to `fake/fake.wav`. Both samples are downloaded, preprocessed and embedded, and the similarity is checked against a threshold of **0.8**. The temporary `fake/` folder is deleted after each attempt.
   - **Match:** the `voice` flag is set on the session and the user is redirected to `/verified`.
   - **No match:** the whole session is cleared, so the user has to log in again.
5. **Verified (`/verified`)** – only reachable with **both** scopes. The `voice` flag is only ever set by the server after a successful comparison, never from user input.
6. **Log out (`/logout`)** – clears the session.

## Security design

- **Passwords** are hashed and salted with bcrypt. Plain-text passwords are never stored.
- **Sessions** use Starlette's `SessionMiddleware`, which signs the cookie with a secret key (`SESSION_SECRET`). A tampered cookie fails verification and the request is treated as anonymous.
- **Authorisation** uses a custom `AuthenticationBackend` that maps session flags to scopes, with `@requires(...)` on each route. Routes that need the voice check require the `voice` scope, so passing the password alone is not enough.
- **Fresh voice check each attempt:** the `voice` flag is removed at the start of every `/compare` request and the session is cleared on a failed match.
- **Usernames** are normalised to lowercase and restricted to letters, numbers and hyphens, which keeps them safe to use in S3 bucket names and prevents `Marko` and `marko` from sharing a bucket.
- **Duplicate usernames** are rejected using a DynamoDB conditional write (`attribute_not_exists`).
- **Enrolment guard:** an existing voice sample can't be overwritten unless the user has passed the voice check.

## Tech stack

| Area | Tools |
| --- | --- |
| Backend | Python, FastAPI, Starlette sessions and authentication, Jinja2 |
| Cloud | AWS S3, AWS DynamoDB, Boto3 |
| Security | bcrypt, signed session cookies (itsdangerous) |
| Voice processing | Resemblyzer, librosa, NumPy, SciPy, sounddevice |
| Frontend | Plain HTML, CSS and JavaScript (`fetch`) |

## Project structure

```
.
├── main.py                 # FastAPI app: routes, auth backend, S3 helpers, voice comparison
└── templates/
    ├── index.html          # Sign-up page
    ├── login.html          # Login page
    ├── samplePage.html     # Enrolment page (record voice)
    ├── popup.html          # Verification page (compare voice)
    └── verified.html       # Page shown after passing both checks
```

## Routes

| Method | Path | Requires | Description |
| --- | --- | --- | --- |
| GET | `/` | – | Sign-up page |
| POST | `/signup` | – | Validate input, hash password, create user, redirect to `/login` |
| GET | `/login` | – | Login page |
| POST | `/login` | – | Check password, start session, redirect to `/record` or `/compare` |
| GET | `/logout` | – | Clear the session, redirect to `/login` |
| GET | `/record` | `password` | Enrolment page |
| POST | `/record` | `password` | Record and store the enrolled voice sample |
| GET | `/compare` | `password` | Verification page |
| POST | `/compare` | `password` | Record a sample, compare it, return a redirect target as JSON |
| GET | `/verified` | `password` + `voice` | Page shown after passing both checks |

## Getting started

### Prerequisites

- **Python 3.11** recommended. Resemblyzer and its dependencies can fail to install on the newest Python releases.
- An AWS account with credentials configured locally (`aws configure`, or environment variables)
- A microphone on the machine that runs the server (see [Limitations](#limitations-and-future-work))
- PortAudio for `sounddevice` (Windows includes it; on Debian/Ubuntu: `sudo apt install libportaudio2`)

### AWS setup

1. **DynamoDB** – create a table named `Users` with partition key `username` (type `String`).
2. **S3** – no manual setup. A bucket named `<BUCKET_PREFIX>-<username>` is created in `eu-west-1` the first time a user enrols. S3 bucket names are **globally unique**, so change `BUCKET_PREFIX` in the code to something unique to you.
3. **IAM** – the credentials need:
   - `dynamodb:PutItem`, `dynamodb:GetItem` on the `Users` table
   - `s3:CreateBucket`, `s3:HeadBucket`, `s3:ListBucket`, `s3:GetObject`, `s3:PutObject`, `s3:DeleteObject`

### Install

```bash
git clone https://github.com/VoiceMFA/<repo-name>.git
cd <repo-name>

python3.11 -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate

pip install fastapi uvicorn jinja2 python-multipart itsdangerous bcrypt boto3 \
            numpy scipy librosa soundfile sounddevice
pip install resemblyzer
```

**Windows note:** Resemblyzer depends on `webrtcvad`, which has no prebuilt Windows wheel and needs a C++ compiler to build. Instead, install the prebuilt fork and skip Resemblyzer's own dependency list:

```bash
pip install matplotlib tqdm torch
pip install webrtcvad-wheels
pip install resemblyzer --no-deps
```

### Configure

The app needs a secret key for signing session cookies. Generate one and set it as an environment variable. Do not hardcode it or commit it.

```bash
python -c "import secrets; print(secrets.token_hex(32))"
```

```bash
# macOS / Linux
export SESSION_SECRET="<value>"

# Windows PowerShell
$env:SESSION_SECRET = "<value>"

# Windows Command Prompt
set SESSION_SECRET=<value>
```

### Run

Run from the folder that contains `main.py` and `templates/`:

```bash
uvicorn main:app --reload
```

Then open <http://127.0.0.1:8000>.

### Try it out

1. Sign up at `/`.
2. Log in at `/login`. New users are taken to the recording page.
3. Click **Record** and speak for 10 seconds to enrol your voice.
4. Log out (`/logout`) and log in again. You now land on the comparison page.
5. Click **Compare** and speak for 10 seconds. A match takes you to `/verified`, a mismatch logs you out.

## Configuration

Set at the top of `main.py` unless noted:

| Setting | Default | Meaning |
| --- | --- | --- |
| `SESSION_SECRET` | *(required, env var)* | Secret used to sign session cookies |
| `TABLE_NAME` | `Users` | DynamoDB table holding user records |
| `BUCKET_PREFIX` | `testbucket` | Prefix for per-user S3 buckets |
| `fs` | `44100` | Recording sample rate (Hz) |
| Similarity threshold | `0.8` | Minimum score for a voice to be treated as a match |

## Limitations and future work

Fixed so far: plain-text passwords, forgeable username cookie, unprotected routes, unchecked repeat password, duplicate usernames, voice check not gating anything, and enrolment overwrite.

Still to do:

- **Server-side recording.** Audio is captured by the server's own microphone with `sounddevice`, so the app only works when run locally. A deployable version would record in the browser (MediaRecorder) and upload the audio.
- **No attempt limiting.** An attacker who knows a password can retry the voice check without restriction. Failed attempts should be counted per user on the server and lead to a lockout or delay.
- **Session lifetime.** Sessions use the default expiry and can't be revoked server-side, since the state lives in a signed (but readable) cookie. A shorter `max_age` and `https_only` cookies are needed before any real deployment.
- **No threshold evaluation.** The 0.8 threshold was chosen by hand. It should be tuned using same-speaker and different-speaker recordings, and tested against replay and synthetic-voice attacks. Voice should be one factor among several, not the only one.
- **User feedback.** Errors such as a wrong password, duplicate username or failed voice match are returned as raw JSON or a silent redirect rather than shown on the page.
- **Storage layout.** One S3 bucket per user does not scale because AWS limits buckets per account. A single bucket with per-user prefixes would be better.
- **Blocking calls.** Recording, S3 access and the embedding model run inside `async` routes and block the event loop while they run.
- **Code structure.** Everything lives in `main.py`, configuration is hardcoded, and there are no automated tests.

## Author

Marko Glavic – [GitHub](https://github.com/MarkoGlavic)
