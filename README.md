#  Class Reminder

**An alarm clock that opens your Zoom class for you.** Save your meeting links, set the days and times, and when a class starts the app opens the link in your browser and launches Zoom.

Free · Offline · ~10–15 MB · Windows 10 / 11

> Built for people who lose track of time, not for skipping class. Skipping without catching up only costs you.

---

## What it does, and what it doesn't

**It does:** open your saved meeting link at the scheduled time and store your schedule in a small local file (`meetings.json`)

**It does not:** record your screen, audio or camera; collect your data; or connect to the internet. Only your browser and Zoom use the internet, when a class opens

## You will need
- Windows 10 or 11
- The Zoom desktop app, installed and logged in
- A laptop that stays awake until class (Step 4)

---

## Setup

### 1. Download
1. Create a folder for the app, e.g. `Documents\ClassReminder`. The app saves `meetings.json` next to itself, so keep it in its own folder
2. Download `ClassReminder.exe` from the **[Releases page](https://github.com/colonelkarani/Class-Reminder/releases/tag/V_1.0.0)** <!-- TODO: Releases link -->, or click the file in this repository 

   ![Select ClassReminder.exe](Info/image1.png)

 then the **Download raw file** icon.
   ![Click Download Icon](Info/image2.png)

### 2. Check it's safe (recommended)
It's fair to be careful with any .exe from the internet. You can:
- **Compare the hash.** In PowerShell run `Get-FileHash .\ClassReminder.exe -Algorithm SHA256` and compare with: C6D7D7DE3B427B4A142979872D93D681391EBFFF1E1BC19233D277D157F56325<!--  SHA-256 -->
- **Read the code:** it's one file, [`app.py`](app.py).
- **Build your own copy:** see [Build it yourself](#build-it-yourself).

### 3. Run it
Double-click `ClassReminder.exe`. Windows may show a SmartScreen warning because I haven't bought a code-signing certificate. If you've checked the file, click **More info → Run anyway**.

![Bypass SmartScreen](Info/Pasted%20image%2020261209122235.png)

### 4. Keep your laptop awake
The app can't wake a sleeping laptop. Set Windows to stay awake through your classes (no mouse-wiggling needed):

1. **Settings → System**
   ![Open System Settings](Info/Pasted%20image%2020261209112159.png)

2. **Power & battery**
   ![Click Power and Battery](Info/Pasted%20image%2020261209112340.png)

3. **Screen, sleep, & hibernate timeouts**
   ![Screen and Sleep Timeouts](Info/Pasted%20image%2020261209112440.png)

4. Change the sleep timer (often 5 minutes) to **5 hours**, or long enough for your next class.
   ![Recommended Timeout Settings](Info/Pasted%20image%2020261209112834.png)

Keep the laptop plugged in and the lid open, since closing it usually puts it to sleep.

> 💡 **Battery tip:** Keep your laptop plugged in during class hours. Modern laptops stop charging at 100%, so leaving it plugged in won't ruin the battery. Heat is the bigger risk, so keep it on a flat, hard surface (not a bed or blanket) with the vents clear. See [HP's guide on laptop battery health](https://www.hp.com/my-en/tech-takes/laptops/explainer/is-it-bad-to-leave-laptop-plugged-in.html) for more.

### 5. Add your meetings
1. Enter the **name**, **time** (24-hour format, e.g. `14:30`), **Zoom link** and the **days** it repeats.
   ![Main App Window](Info/Pasted%20image%2020261209115322.png)

   
   ![Add Meeting Form](Info/Pasted%20image%2020261209115540.png)
2. Click **Add**, then **Open Now** to test.
3. When the browser asks to open Zoom, tick **Always allow** so future classes open without a click.
   ![Browser Always Allow Prompt](Info/Pasted%20image%2020261209120042.png)

### 6. Leave it running
**Minimize it, don't close it.** It sits quietly in the background and checks the clock once a second.

---

##  Before your first class
Zoom will join automatically, so make sure you're not live by accident:

- [ ] In Zoom, turn on **Mute my microphone when joining** and **Turn off my video when joining** (*Settings → Audio* and *Video*).
- [ ] Zoom is logged in.
- [ ] You tested with **Open Now** and chose **Always allow**.
- [ ] The sleep timer covers your class.

## Troubleshooting

| Problem | Try this |
| :--- | :--- |
| Nothing opened at class time | Was the app still running and the laptop awake? Check the time is in 24-hour format and the right day is ticked. |
| Browser opens, Zoom doesn't | Check the Zoom desktop app is installed, and allow the browser to open it. |
| Browser asks every time | Tick **Always allow** in the prompt. |
| SmartScreen blocks it | **More info → Run anyway**. |
| Antivirus flags it | Common for unsigned apps. Check the hash, or run or build from source. |
| Meetings vanished | Run the app from the same folder each time. `meetings.json` lives beside the .exe. |

Still stuck? Open an [issue](../../issues) or message me.

**Uninstall:** close the app and delete its folder. Nothing else is installed.

---

## Build it yourself

<details>
<summary>Run from source or compile your own .exe</summary>

```
python classreminder.py
```

To make an .exe (needs Python):
```
pip install pyinstaller
pyinstaller --onefile --windowed classreminder.py
```
The .exe appears in `dist`
Your hash will differ from the published one. That's normal.

![Compile Yourself](Info/Pasted%20image%2020261209114404.png)

</details>

## Resource usage

| | |
| :--- | :--- |
| **RAM** | ~30–50 MB |
| **CPU** | Near 0% (checks the clock once a second) |
| **Disk** | ~10–15 MB for the .exe, a few KB for `meetings.json` |
| **Network** | None from the app |
| **Battery** | Negligible |

---

Made by **Victor Karani** · [Message me if you'd like to support this](#)   
License: MIT
