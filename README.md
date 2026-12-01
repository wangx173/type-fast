<div align="center">

<img src="assets/icon/type-fast.svg" alt="Type Fast app icon: a keyboard key labeled with the letter A and the Chinese/Japanese character 文 (&quot;text&quot;), with speed lines" width="128" height="128">

# Type Fast

**Type in one language. Get it in another — as you type.**

A tiny macOS translator that pops up with a hotkey, streams translations from
OpenAI or Azure AI Foundry, and copies the result for you.

[![CI](https://github.com/wangx173/type-fast/actions/workflows/ci.yml/badge.svg)](https://github.com/wangx173/type-fast/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/wangx173/type-fast)](https://github.com/wangx173/type-fast/releases/latest)
[![Platform](https://img.shields.io/badge/platform-macOS-lightgrey)](#install)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="docs/images/demo.png">
  <img src="docs/images/demo.gif" alt="Type Fast over a chat app, replying twice: each English reply is translated into polite Japanese, pasted into the chat when the hotkey hides Type Fast, and sent." width="720">
</picture>

<sub>Press <b>⇧⌘Space</b> in any app, type, and press <b>⇧⌘Space</b> again to paste the translation.</sub>

</div>

## Features

- ⚡ **Live translation** — the translation streams in as you type; as you keep
  typing, finished lines aren't re-translated.
- ⌨️ **Spotlight-style hotkey** — press **⇧⌘Space** in any app to pop up a
  minimal window; press it again or **Esc** to go back.
- 🪟 **Stays out of your way** — the window is slightly see-through and fades
  further while you work in another app.
- 📋 **Auto-paste** — press the hotkey again and the finished translation is
  pasted into your app. It is on your clipboard too.
- 🌍 **16 languages + auto-detect** — English, Japanese, Chinese, Korean,
  Spanish, French, German, and [more](docs/usage.md#languages).
- ✨ **No translation mode** — pick **Same as input** to keep your text in its
  own language and just [clean it up and polish it](docs/usage.md#no-translation).
- 🎩 **Tone control** — Polite, Casual, Formal, Business, Friendly, Neutral,
  Tech (keeps technical terms as practitioners write them), your own custom
  instruction, or **Auto**, which picks the tone that fits what you wrote.
- 🎙️ **Voice input** — press **⇧⌘M** in any app, speak, and press it again:
  your speech is transcribed, cleaned of "um"s and false starts, translated,
  and shown for review. Press **⇧⌘Space** to hide and paste into your app.
  Or click the mic in the window to dictate there.
- 🔌 **OpenAI or Azure AI Foundry** — bring your own key, switch providers in Settings, and pick an OpenAI model or your own Foundry deployment.

## Screenshots

<table>
  <tr>
    <td align="center" width="50%">
      <img src="docs/images/hotkey.png" alt="Minimal window summoned with the hotkey, translating Japanese to English">
      <br><sub><b>Summon anywhere</b> — a minimal popup with ⇧⌘Space</sub>
    </td>
    <td align="center" width="50%">
      <img src="docs/images/languages.png" alt="Auto-detected English translated into Spanish with a Business tone">
      <br><sub><b>Pick a language and tone</b> — or let it auto-detect</sub>
    </td>
  </tr>
</table>

## Install

1. Download `Type-Fast-macos-arm64.zip` from the
   [latest release](https://github.com/wangx173/type-fast/releases/latest),
   unzip it, and drag **Type Fast.app** into `/Applications`. The prebuilt app
   requires an Apple Silicon Mac; on Intel Macs,
   [run from source](docs/development.md#run-from-source).
2. The app is ad-hoc signed, not notarized, so macOS blocks the first launch:
   - **macOS 15 and later:** open the app once, then go to **System Settings →
     Privacy & Security** and click **Open Anyway**.
   - **macOS 14 and earlier:** right-click the app → **Open** → **Open**.
3. Set your OpenAI API key in **Settings → OpenAI → Set API Key…** (⌘,).

To use Azure AI Foundry instead, choose **Settings → Azure AI Foundry → Set Endpoint, Key & Deployment…**,
or follow the [Foundry setup guide](docs/foundry-setup.md), or let
[a setup script](docs/foundry-setup.md#set-up-with-a-script) do it for you.
Switch between them in **Settings → Provider**; the bottom of the window shows
which one is in use.

To run from source, see [Development](docs/development.md).

## Usage

Press **⇧⌘Space** in any app and type in the top box. The translation appears
below shortly after you pause, or right away when you end a sentence or press
Return. When it finishes, it is copied to the clipboard. Press **⇧⌘Space** to
go back to your app and paste it there (if the translation is still coming in,
it is pasted as soon as it finishes, provided that takes under 5 seconds and
you don't click or type first), or **Esc** to go back without pasting.
The first time, Type Fast asks you to allow it in **Accessibility** settings
so it can paste; see [Auto-paste](docs/usage.md#auto-paste).

| Shortcut                   | Action                                    |
|----------------------------|-------------------------------------------|
| **⇧⌘Space**                | Show Type Fast, or hide it and paste      |
| **Esc**                    | Hide the window without pasting           |
| **⌘L**                     | Show the language and tone pickers        |
| **⇧⌘M**                    | Show Type Fast and start voice input; press again to stop and translate |
| **⌘,**                     | Set your OpenAI API key                   |

The **Settings** menu also lets you change the model (OpenAI) or deployment
(Azure AI Foundry), the hotkey, the window
transparency, the custom tone, and voice input, and turn auto-paste off. See the [usage guide](docs/usage.md) for
details.

## Documentation

| Guide                                    | What's inside                                            |
|------------------------------------------|----------------------------------------------------------|
| [Usage](docs/usage.md)                   | Window layouts, hotkey, auto-paste, languages, tone, and voice input |
| [Configuration](docs/configuration.md)   | API keys, Azure AI Foundry, models, and saved settings   |
| [Foundry setup](docs/foundry-setup.md)   | Create a Foundry resource, deploy a model, and connect   |
| [Development](docs/development.md)       | Run from source, test, build the `.app`, file issues/PRs |

## Roadmap

- Store the API key in the macOS Keychain instead of a key file.
- Sign and notarize the app with a Developer ID.
- A menu-bar wrapper (and hiding the Dock icon).

## License

[MIT](LICENSE) © Xiang Wang
