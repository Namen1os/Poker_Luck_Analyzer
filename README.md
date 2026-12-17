# 📊 Poker Luck Analyzer

**Poker Luck Analyzer** is a tool for mathematical analysis of card luck in poker. Find out where you got lucky with the cards and where you didn't, and how much of your result is luck and how much is skill.

## 🔒 The program works completely offline: your hand histories and data are never sent anywhere!

## 📸 Screenshots

<details>
<summary>Click to expand</summary>
<img width="1282" height="872" alt="Demo1" src="https://raw.githubusercontent.com/Namen1os/Poker_Luck_Analyzer/main/1.png" />
-
<img width="1248" height="612" alt="Demo2" src="https://raw.githubusercontent.com/Namen1os/Poker_Luck_Analyzer/main/2.png" />
-
<img width="1248" height="612" alt="Demo3" src="https://raw.githubusercontent.com/Namen1os/Poker_Luck_Analyzer/main/3.png" />
</details>

---

## 🚀 About

Standard tracker graphs show only a general "All-in EV" figure and miss the following:

- The luck of the hole cards you were dealt preflop, compared with the expected average.
- How well the board connects with your pocket pair, compared with the expected random outcome.
- How well the board connects with your hole cards relative to your opponents' known cards.

**Poker Luck Analyzer solves this problem.** It processes hand histories from the major poker rooms and builds a clear mathematical model of luck for each street of a hand, both in hand-strength percentage points (pp) and in modeled profit/loss in big blinds (BB).

## 📥 Download and Run

1. Go to the project's main page: **https://github.com/Namen1os/Poker_Luck_Analyzer**.
2. In the **Releases** section, click `PokerLuckAnalyzer.zip`.
3. Extract the `.zip` archive to any folder you like and run the executable file.

> ⚠️ **Note:** Here is the [VirusTotal report](https://www.virustotal.com/gui/file/94e052e9b140b61212d86025227c1f6e9648d0dac9e7e82642defe6869f0ca62?nocache=1), which clearly shows that the program contains no malicious or dangerous code. If Windows SmartScreen shows a warning on launch, click *"More info"* -> *"Run anyway"*. This happens because the program has no paid developer code-signing certificate.

## 📊 Mathematical Model and Algorithms

<details>
<summary>Click to expand</summary>

### 1. Two-level analysis (tabs)

- **Tab 1: Luck without taking opponents' cards into account**
  Evaluates the pure luck of the board cards and the strength of the hole cards relative to the canonical distribution:
  - **Preflop**: comparison with the theoretical table of the `169` canonical Hold'em hands (`0.09945` sigma).
  - **Flop**: Monte Carlo simulation over `20,000` board runouts.
  - **Turn**: combinatorial calculation over `45,540` possible runouts.
  - **River**: full combinatorial enumeration of 990 possible opponent hand combinations ($C_{45}^2$).

- **Tab 2: Luck against opponents' cards (Showdown)**
  Runs for hands where the opponents' cards are revealed at showdown:
  - Runs `5,000` Monte Carlo simulations per hand against the opponents' actual cards, taking folded ("dead") cards into account.
  - Lets you evaluate "coolers" and equity realization at showdown.

### 2. Units of measurement

- **Percentage points (pp / %)**: the pure mathematical deviation of the cards dealt from the expectation.
- **Big blinds (BB)**: a weighted value that takes into account the pot size at the moment of betting on a particular street.

### 3. Statistical reliability and Z-Score

For each street, the following are calculated:

- **Z-Score** and the mathematical deviation.
- **95% confidence interval** (shown as a semi-transparent gray band with side ticks on the scale), which displays the range of natural statistical fluctuation for the current hand sample size.

</details>

---

## 🖥️ Features and Interface

- **Convenient export of results**:
  - 💾 **Save PNG**: high-resolution export, with the image height automatically fitted to the content.
  - 🖼 **Copy image**: an instant snapshot of the graphical report to the clipboard, with a `✓` confirmation.
  - 📝 **Copy text**: a structured report with the correct column order (`Street | Hands | Deviation | Conclusion`) for posting in blogs and chats.
- **Folder scanner and filtering**:
  - Automatic search for hand history folders via the `ИсторияРук.ini` configuration file.
  - A flexible dialog for filtering hands by date, game type, Hero nickname and limits.

## 🌐 Supported Poker Rooms and Support Status

The analysis algorithms have currently gone through a full calibration cycle for **PokerStars** and tracker exports. Support for other poker rooms is under **active development and beta testing** (the depth of analysis and the number of recognized streets may vary by game variant).

| Poker room / Source | Status | Support details |
|--|--|--|
| **PokerStars** | 🟢 **Full support** | Full mathematical calculation of all streets (Preflop, Flop, Turn, River, Showdown). |
| **HM3 / H2N** (archives) | 🟢 **Full support** | Full support for exported hand histories. |
| **GGPoker / Natural8** | 🟡 **Beta** | Analysis of preflop and key streets (being actively improved). |
| **888poker, Winamax, Party, WPN, iPoker** | 🟡 **Beta** | Initial support (being expanded). |

### 🤝 Help Improve the Hand History Parsers

Hand history formats change from time to time in different poker rooms. If the program skips individual streets or hands when analyzing hands from your poker room:

1. **Send examples of hand history files (`.txt` / `.log`).**
2. 🔒 **Privacy**: you can edit the file in any text editor and **change your nickname** (for example, to `Hero` or `Player1`). Only the structure of the hand matters for improving the algorithm.
3. 📩 **Where to send them**: open an issue on [GitHub Issues](https://github.com/Namen1os/Poker_Luck_Analyzer/issues).

*Your example hands will help add full calculation of all streets for your poker room in upcoming updates!*

### Localization

The application is fully translated into 7 languages, with automatic or manual selection:

- 🇷🇺 Russian (`RU`)
- 🇬🇧 English (`EN`)
- 🇺🇦 Ukrainian (`UA`)
- 🇩🇪 German (`DE`)
- 🇪🇸 Spanish (`ES`)
- 🇫🇷 French (`FR`)
- 🇵🇹 Portuguese (`PT`)

## 💻 System Requirements

- **OS**: Windows 10 / Windows 11 (64-bit).
- **Platform**: .NET 10.0 (no .NET installation is needed with the portable self-contained release).

## ⚡ Support the Author

The project is created and developed out of enthusiasm. If **Poker Luck Analyzer** helps you analyze your play and saves you time, you can support the development:

- ⚡ **Bitcoin Lightning Network (Wallet of Satoshi)**: `puzzledlumber565@walletofsatoshi.com`
- 🌐 **Page with other donation options**: https://namen1os.github.io/Poker_Luck_Analyzer/index.html
- ⭐ Give the project a **Star** on GitHub and share your reports with fellow players!

## 🔒 Privacy and Security

**Poker Luck Analyzer** is built on a **privacy-first** principle:

- It contains no network modules for sending statistics.
- It requires no registration.
- All calculations are performed locally on your computer. Your hand histories and nicknames never leave your device.*

\* If you want your nickname to appear when exporting images or text, set the *ShowRealNickname* value in the *[Settings]* section of the *LuckAnalyzer.ini* file to **true**.
