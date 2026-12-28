<div align="center">

# kkomi

**A tiny AI friend that lives on your desktop and actually does your chores.**

English · [한국어](README.ko.md)

[![Latest version](https://img.shields.io/github/v/release/k2omi/kkomi-releases?label=version&color=c8602f)](https://github.com/k2omi/kkomi-releases/releases/latest)
[![Downloads](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fkkomi.co.kr%2Fshop%2Fapi%2Fdownloads&query=%24.count&label=downloads&color=c8602f)](https://github.com/k2omi/kkomi-releases/releases)
![Windows 10 and 11](https://img.shields.io/badge/Windows-10%20%7C%2011-555)

<img src="images/kkomi.gif" width="800" alt="kkomi is asked to tidy up receipts, runs to the folder, climbs a ladder, sorts the files and comes back with a table">

### [Download for Windows](https://kkomi.co.kr/download/kkomi-Setup.exe) · [Website](https://kkomi.co.kr/en/)

Free · Windows 10 and 11, 64-bit · about 400 MB

</div>

*The animation uses the character's real movements on an example desktop.*

## What it does

**Ask in your own words.** "Put these receipts in a table and delete the duplicate." kkomi runs over to the folder, sets up a ladder and gets to work.

**Drop files on it.** It takes them and reads them.

**Get the result, not just advice.** Save tables as CSV and open finished files right from the bubble.

<p align="center"><img src="images/en-chat.png" width="420" alt="A question and kkomi's answer in a speech bubble"></p>

It also searches the web and shows its sources, turns numbers into charts, and can draw pictures if you connect OpenAI. You can have more than one, each with its own name, role, way of talking and folder.

## Your files, on your terms

<p align="center"><img src="images/en-ask.png" width="420" alt="kkomi asks for permission before deleting a file"></p>

- **It works in the folder you choose.** To change a file outside it, it asks first.
- **You choose how often it asks**: every time, only before deleting or running commands, or never inside the folder. Characters connected to OpenAI check with you once, before they start.
- **You can go back.** The folder is backed up before each task. Installed programs and anything sent over the internet can't be undone.
- **What you type, your files and your API key never go to kkomi's server.** What a task needs goes straight to the AI you chose. With **This computer**, your chats and files never leave your PC.

## Dress it up

<p align="center">
<img src="images/fox.png" width="150" alt="Fox"> <img src="images/unicorn.png" width="150" alt="Unicorn"> <img src="images/sheep.png" width="150" alt="Sheep"> <img src="images/wizard.png" width="150" alt="Wizard"> <img src="images/mint.png" width="150" alt="Mint">
</p>

A fox today, a wizard tomorrow. Everything in the [shop](https://kkomi.co.kr/shop/en) is free for now, and some items need a free account.

## Get started

1. [Download](https://kkomi.co.kr/download/kkomi-Setup.exe) and install.
2. Pick an AI.
   - **Use it for free:** choose **This computer** and kkomi downloads an AI that fits your graphics card (2.8 to 7 GB). No API key needed.
   - **For harder jobs:** paste an API key from [Claude](https://platform.claude.com/settings/keys) or [OpenAI](https://platform.openai.com/api-keys). You pay them directly for what you use.
3. Say hello, or try the practice receipts that come with the app.

Windows may say "Windows protected your PC", because the app isn't code-signed yet. If you downloaded it from the link above, choose **More info**, then **Run anyway**.

## Questions

**Is it open source?** No. kkomi is free to use, also at work or school, but the source code isn't public. This repository is its home page on GitHub: news, questions and ideas are welcome here.

**Can I use it without an API key?** Yes. It runs Gemma 4 on your own computer with [llama.cpp](https://github.com/ggml-org/llama.cpp). With 8 GB of graphics memory or more, it can also read, organize and edit files. With less, or without a graphics card, it suggests an AI for chatting. It can't delete files or run programs. It is a small AI and can be wrong, so check anything important.

**Can I connect Ollama or LM Studio?** Yes. Type the address under **Own server** in Settings. Other servers that speak the OpenAI format, such as OpenRouter, work too. Models that support tool calling can also work with files.

**Mac or Linux?** Not yet, only Windows.

**Is it made by Anthropic or OpenAI?** No. kkomi is an independent app made by one person. There may be rough edges, and AI makes mistakes, so keep a copy of important files.

**Something broke, or you have an idea?** [Open an issue](https://github.com/k2omi/kkomi-desktop/issues). Please don't post API keys or private files.

---

If kkomi made you smile, a ⭐ helps other people find it.

[Terms of use](https://kkomi.co.kr/shop/use-en) · [What changed](https://github.com/k2omi/kkomi-releases/releases) · © 2026 kkomi
