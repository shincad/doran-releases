# Pokjak

**You asked several AIs. Now reach a conclusion.**

[한국어](README.md) · [Website](https://shincad.github.io/doran-releases/en.html) · [Manual](https://shincad.github.io/doran-releases/manual/en.html) · [Changelog (Korean)](CHANGELOG.md)

Pokjak is a Windows app that sends one question to ChatGPT, Claude, Gemini, DeepSeek and Muse, shows **only the points where they disagree**, and turns your decisions into a single document.

### [Download the installer](https://github.com/shincad/doran-releases/releases/latest/download/Pokjak-Setup.exe)

64-bit Windows 10 and 11 · Free · No administrator rights · [Zip without installation](https://github.com/shincad/doran-releases/releases/latest/download/Doran-win-x64.zip)

![Ask, decide the differences, take the document](img/demo-en.gif)

The text on screen is an example, not real answers from these AIs.

## How it works

1. Write a question and send it to the AIs you choose.
2. Decide only the points where they disagree, seeing who said what and why.
3. Copy the finished document, or save it as Word, Markdown or PDF.

![Points where the AIs disagree](manual/img/6-issues-en.png)

![The finished document](manual/img/7-final-en.png)

## Getting started

1. Download and run [Pokjak-Setup.exe](https://github.com/shincad/doran-releases/releases/latest/download/Pokjak-Setup.exe).
2. Press **Connect DeepSeek and Muse** on the start screen. No account is needed.
3. Press **Use an example question** and try it.

The program is not signed yet, so Windows may show a warning. Continue only if you downloaded it from this repository. SHA-256 values are on the [release page](https://github.com/shincad/doran-releases/releases/latest). It has been tested on Windows 11. The interface is available in Korean, English, Japanese and Simplified Chinese.

## Connections

Every AI works by copy and paste with nothing connected. Automatic connections remove that step.

| AI | Automatic connection | What you need |
|---|---|---|
| DeepSeek, Muse | Free models in OpenCode | One button |
| DeepSeek, Muse | OpenCode Go plan | Paid subscribers only. Enter your Go key |
| ChatGPT | Codex, OpenAI's official command line | Sign in, a free account is fine |
| Gemini | Your signed-in Chrome | Install a Chrome extension once |
| Claude | The official Claude Code | Paid plan only. Free accounts copy and paste |

## Updates

- **Pokjak** shows a button when a new version is available. Nothing changes until you press it, and a failed update is rolled back.
- **Connection programs** that Pokjak downloaded (Codex, OpenCode) are updated automatically at startup once a new version has been tested, about 100 to 200 MB each time. They come from the official sources and are rejected if the checksum differs.

## Where your text goes

- Your question goes to the AIs you choose. The collected answers also go to the AI that organizes them and writes the final document.
- History stays in `%LOCALAPPDATA%\Doran` on your PC. Pokjak has no server and sends no usage statistics. It asks GitHub for new versions at startup.
- Pokjak does not read passwords or cookies. Each company's own retention and training policy applies, so do not enter personal or customer data.

## Please note

- Answers and final documents can be wrong. Ask a professional about health, money, law or electricity.
- It is not fully clear how far each company's terms allow automatic connections, especially for OpenCode's free models and Claude plans. Use copy and paste if in doubt.
- This project is not affiliated with OpenAI, Anthropic, Google, Meta, DeepSeek or OpenCode.

## License

Free to download and use. The source code is not public, and redistribution terms have not been decided yet. See [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) for bundled components. Please report problems in [Issues](https://github.com/shincad/doran-releases/issues).

## Developer

written by jwshin · [github.com/shincad](https://github.com/shincad)
