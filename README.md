# Welcome to Nibi — PRC LET Reviewer

Nibi is an offline-first desktop reviewer built around the official PRC Enhanced Table of Specifications (TOS). Your uploaded PDFs, study progress, and API keys stay privately on your own computer.

**Download the latest version here:**  
https://github.com/iskatyyyyyy/nibi-releases/releases/latest

---

### Installing on Windows (Windows 10 / 11)

1. Open the **Releases** link above and scroll down to **Assets** at the bottom of the latest release.
2. Download **`Nibi_x.x.x_x64-setup.exe`** (ignore `.sig`, `.tar.gz`, and `latest.json`—those are only for automatic updates).
3. Double-click the downloaded `.exe` file to start installation.
4. **If Windows shows a blue "Windows protected your PC" pop-up:**
   * This is normal—it only appears because Nibi is an independent app without a paid corporate certificate.
   * Click **More info**, then click **Run anyway**.
5. Follow the setup wizard to finish installing, then open **Nibi** from your **Start Menu**.

---

### Installing on Mac (Apple Silicon — M1, M2, M3, M4)

1. Open the **Releases** link above and scroll down to **Assets** at the bottom of the latest release.
2. Download **`Nibi_x.x.x_aarch64.dmg`** (ignore `.sig`, `.tar.gz`, and `latest.json`).
3. Double-click the `.dmg` file and drag the **Nibi** icon into your **Applications** folder.
4. **Allow Nibi to open (One-Time macOS Security Step):**  
   Because Nibi is an independent app not downloaded from the Mac App Store, macOS will block the first launch with a *"Not Opened"* or *"Nibi is damaged and can't be opened"* warning. Use **Option A** (fastest and works on all macOS versions):

   * **Option A — Terminal (Recommended, 10 seconds):**
     1. Press `Command + Space`, type **Terminal**, and press **Enter**.
     2. Copy and paste this exact line, then press **Enter**:
        ```bash
        xattr -cr /Applications/Nibi.app
        ```
     3. Close Terminal and open **Nibi** normally from your **Applications** folder.

   * **Option B — System Settings (If you see *"Not Opened"* instead of *"damaged"*):**
     1. Try opening **Nibi** once from **Applications**, then click **Done** on the warning popup.
     2. Open the **Apple menu () → System Settings → Privacy & Security**.
     3. Scroll down to **Security**, click **Open Anyway** next to Nibi, and enter your Mac login password.

You only need to do this once—every launch after that works by double-clicking **Nibi** normally.

---

### How to Start Using Nibi (First 5 Minutes)

When you launch Nibi for the very first time, give it **5–10 seconds** to start its local study engine on your laptop.

#### 1. Set Up Your LET Profile
Complete the welcome screen by entering your name and selecting your LET specialization (e.g., Mathematics, Science, etc.). Nibi uses this to load the exact PRC exam topics and subtest weights for your major.

#### 2. Get & Connect Your Free AI Key (Required for Ask Nibi & Auto-Quizzes)
An **API key** is simply a free personal access code that lets Nibi talk to an AI assistant for explanations and practice questions. **No credit card is required** for the free tier—pick either option below (or add both as a backup):

##### Option A: Google AI Studio (Gemini — Recommended)
1. Open **[Google AI Studio API Keys](https://aistudio.google.com/api-keys)** in your browser.
2. Sign in with your **personal Gmail account** *(avoid school or work emails, as some organizations block API keys)*.
3. If prompted on your first visit, accept the Terms of Service.
4. Look for an automatically created key—or click **Create API key** in the top-right corner, give it a simple name like `Nibi`, pick or create a default project, and click **Create key**.
5. Click the **Copy** icon beside your new key (it looks like a long code starting with `AIza...`).

##### Option B: Groq (Fast Alternative / Backup)
1. Open **[Groq Console API Keys](https://console.groq.com/keys)** in your browser.
2. Create a free account or sign in (you can use your Google account or email).
3. Click **Create API Key**, type `Nibi` as the name, and click **Submit**.
4. **Copy the key immediately** (it starts with `gsk_...`)—Groq only shows the full key once for security. *(If you accidentally close the popup, just click **Create API Key** again to make a new one.)*

##### Paste Your Key into Nibi
1. Inside Nibi, click **Settings** in the bottom-left sidebar.
2. Under **AI Study Engine**, paste your Google AI Studio and/or Groq key into the matching box and click **Save**.
3. Your key stays strictly private inside your laptop's built-in password vault (Windows Credential Manager or macOS Keychain) and is never shared.

#### 3. Upload Your Reviewer PDFs
* **Why do topics already appear in Syllabus with `No notes yet`?**  
  Those are the official PRC exam domains pre-loaded as your master checklist so you can immediately see which exam topics you still need reviewers for. Your **Today** progress bars also start at `0%` (`Not started`) until you practice.
* Click **`+ Add file`** (top-right in **Syllabus**) or open **Library** in the bottom-left sidebar to upload your LET reviewer PDFs.
* Wait for indexing to finish—Nibi automatically reads your PDFs, maps your notes onto the matching PRC Syllabus topics, and unlocks your **Mind Map**, **Practice**, and **Ask Nibi** features.

#### 4. Your Daily Study Flow
* **Today:** Start here every day. Your **Priority Queue** automatically tells you which PRC topics to review next based on exam weight, weak areas, and spaced-repetition (FSRS) due dates.
* **Syllabus:** Track your coverage across General Education, Professional Education, and your Major. Any topic showing `No notes yet` is a coverage gap in your PDFs.
* **Practice:** Drill flashcards and practice questions generated from your notes to raise your mastery score.
* **Ask Nibi:** Ask questions or request step-by-step explanations grounded directly in your uploaded reviewer PDFs.
* **Mind Map:** Explore how extracted concepts connect across your uploaded notes.
* **Mock Exam:** Take timed, PRC-weighted mock exams to test your readiness against the 50% subtest floor and 75% passing average.

#### 5. How to Update Nibi Later
When a new version of Nibi is released, a quiet update banner will appear inside the app—or you can open **Settings → App Updates → Check for updates** and click **Download & restart**. Your uploaded PDFs, flashcards, exam history, and API keys are never erased during an update.

---

### Quick Troubleshooting

* **Mac still says *"Nibi is damaged"* after dragging to Applications:** Make sure Nibi is inside the main `/Applications` folder (not running from inside the `.dmg` window or Downloads), then run `xattr -cr /Applications/Nibi.app` in Terminal again.
* **Google AI Studio won't let me create an API key:** Sign out and switch to a personal `@gmail.com` account—university and company Google accounts often restrict AI Studio.
* **App says it cannot connect on startup:** Close Nibi completely, wait 3 seconds, and reopen it. If your antivirus prompted about `nibi-backend`, allow it so the local study engine can run.
* **Ask Nibi or quiz generation isn't responding:** Check **Settings → AI Study Engine** to verify your API key was copied completely without extra spaces, and make sure you are connected to the internet (reading PDFs and reviewing saved flashcards work offline, while AI generation requires internet).
