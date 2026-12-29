# Eyeshine Studio — GitHub Pages (AES-256-GCM Encrypted)

A 100% client-side browser version of **Eyeshine Studio**.
The entire application (`HTML`, `CSS`, `JS`) is encrypted inside `docs/app.enc.json` using **PBKDF2-SHA256 (250,000 iterations) + AES-256-GCM**. Without the password, visitors only see the login screen and opaque ciphertext.

## What's Inside
- **`docs/`** — **Publish this folder on GitHub Pages!** Contains only:
  - `index.html` (password login gate + WebCrypto decryptor)
  - `app.enc.json` (AES-256-GCM encrypted studio bundle)
  - `.nojekyll`
- **`src/`** — Unencrypted source code *(ignored by `.gitignore` — do NOT commit to a public repo)*.
- **`build_encrypted.mjs`** — Re-encrypts `src/` into `docs/app.enc.json` *(also ignored by `.gitignore`)*.

---

## Publish on GitHub Pages (4 Steps)

1. Create a new repository on GitHub (e.g. `eyeshine-studio`).
2. From inside `eyeshine_ghpages/`, initialize git and push (only `docs/` and `README.md` will be committed because `.gitignore` excludes `src/` and `build_encrypted.mjs`):
   ```bash
   cd /home/lantuin/develop/OTUS/eyeshine_ghpages
   git init
   git add .
   git commit -m "Deploy encrypted Eyeshine Studio"
   git branch -M main
   git remote add origin https://github.com/<YOUR_USERNAME>/eyeshine-studio.git
   git push -u origin main
   ```
3. On GitHub, go to **Settings → Pages**:
   - **Source:** `Deploy from a branch`
   - **Branch:** `main` · **Folder:** `/docs`
   - Click **Save**.
4. Wait ~1 minute and open `https://<YOUR_USERNAME>.github.io/eyeshine-studio/` — enter your passphrase to unlock.

---

## Test Locally First
WebCrypto requires HTTPS (GitHub Pages) or `localhost`:
```bash
python3 -m http.server 8080 --directory /home/lantuin/develop/OTUS/eyeshine_ghpages/docs
```
Open `http://localhost:8080` and unlock with your passphrase.

---

## Change Password or Rebuild After Editing `src/`
```bash
node /home/lantuin/develop/OTUS/eyeshine_ghpages/build_encrypted.mjs --password "new_password"
```
Then commit and push the updated `docs/app.enc.json`.

---

## Browser Requirements (for End Users)
- **Nothing to install** (no Python, no FFmpeg).
- Recommended browser: **Chrome, Edge, or Brave** (or Safari 16.4+) for hardware-accelerated WebCodecs H.264 MP4 export.
- Drop any local `.mp4` onto the studio — videos never leave the user's computer, and existing `.eyeshine.json` project files can be imported/exported directly.
