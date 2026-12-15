<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Texzel/.github/main/profile/logo-dark.png">
    <img src="https://raw.githubusercontent.com/Texzel/.github/main/profile/logo-light.png" alt="Texzel" width="420">
  </picture>
</p>

<h1 align="center">The self-hosted platform for voice recordings</h1>

<p align="center">Transcripts, speakers, summaries and tasks, on your own hardware or with the cloud APIs you choose.</p>

<p align="center">
  <a href="https://texzel.com">Website</a> &nbsp;&nbsp;
  <a href="https://texzel.com/demo/">Demo</a> &nbsp;&nbsp;
  <a href="https://texzel.com/docs/">Docs</a> &nbsp;&nbsp;
  <a href="https://github.com/Texzel/texzel-extensions#extensions">Extensions</a> &nbsp;&nbsp;
  <a href="https://github.com/Texzel/texzel-ext#readme">Extension SDK</a> &nbsp;&nbsp;
  <a href="https://github.com/Texzel/texzel-ms#readme">Model stack</a>
</p>

<p align="center">
  <a href="https://texzel.com/demo/"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Texzel/.github/main/profile/app-dark.webp">
    <img src="https://raw.githubusercontent.com/Texzel/.github/main/profile/app-light.webp" alt="A recording in Texzel: the summary, key points and tasks on the left, and the transcript with speaker names, languages and a translation on the right" width="100%">
  </picture></a>
</p>

## What it does

| | |
|---|---|
| **Transcribe** | Finds the language of each part of a recording, writes it in its own script, and translates it if you want |
| **Diarize** | Separates the voices and suggests names from saved voice profiles |
| **Summarize** | Writes the title, the summary and the tasks, with owners and due dates |
| **Search and ask** | Finds every word that was said, and answers questions with links to the moment |
| **Automate** | Runs workflows with triggers, conditions and approvals, and sends the results to your apps |

## Connect your apps

13 official [extensions](https://github.com/Texzel/texzel-extensions#extensions): CalDAV, Finlynq, Gitea, Mattermost, Microsoft, n8n, NocoDB, Notifications, Obsidian, Todoist, Vikunja, Webhooks and WordPress. Each one shows what it can read and which servers it reaches before you install it.

To build your own, use the [Python SDK](https://github.com/Texzel/texzel-ext) and the [repo template](https://github.com/Texzel/texzel-ext-repo-template).

## Recorders

Texzel firmware for these four is in development. You can also record with an Android phone or a Linux desktop, or import audio files.

<table>
  <tr>
    <td align="center" width="25%"><a href="https://texzel.com/devices/omi-cv1/"><img alt="Omi CV1" src="https://raw.githubusercontent.com/Texzel/texzel-fw/main/docs/devices/omi-cv1.jpg"></a><br>Omi CV1</td>
    <td align="center" width="25%"><a href="https://texzel.com/devices/omi-devkit-2/"><img alt="Omi DevKit 2" src="https://raw.githubusercontent.com/Texzel/texzel-fw/main/docs/devices/omi-devkit-2.jpg"></a><br>Omi DevKit 2</td>
    <td align="center" width="25%"><a href="https://texzel.com/devices/respeaker-clip/"><img alt="reSpeaker Clip" src="https://raw.githubusercontent.com/Texzel/texzel-fw/main/docs/devices/respeaker-clip.jpg"></a><br>reSpeaker Clip</td>
    <td align="center" width="25%"><a href="https://texzel.com/devices/xiao-esp32s3-sense/"><img alt="XIAO ESP32S3 Sense" src="https://raw.githubusercontent.com/Texzel/texzel-fw/main/docs/devices/xiao-esp32s3-sense.jpg"></a><br>XIAO ESP32S3 Sense</td>
  </tr>
</table>

## Repositories

| Repository | What it is |
|---|---|
| [texzel-extensions](https://github.com/Texzel/texzel-extensions) | The official extensions |
| [texzel-ext](https://github.com/Texzel/texzel-ext) | The extension SDK and the `texzel` command |
| [texzel-ext-repo-template](https://github.com/Texzel/texzel-ext-repo-template) | Your own signed extension repo |
| [texzel-ms](https://github.com/Texzel/texzel-ms) | The model stack: speech, speakers, translation and text models on one GPU |
| [texzel-sr](https://github.com/Texzel/texzel-sr) | The speech router: one speech-to-text API in front of several models |
| [texzel-trl](https://github.com/Texzel/texzel-trl) | Puts Tamil that a model wrote in another script back in Tamil script |
| [texzel-app](https://github.com/Texzel/texzel-app) | The Android app |
| [texzel-tray](https://github.com/Texzel/texzel-tray) | The tray app for Linux |
| [texzel-fw](https://github.com/Texzel/texzel-fw) | The firmware for wearable recorders. Tested on a computer, not on real recorders yet |
| [texzel-proto](https://github.com/Texzel/texzel-proto) | The protocol between a recorder, a phone and the server |
| [texzel-updates](https://github.com/Texzel/texzel-updates), [texzel-updater](https://github.com/Texzel/texzel-updater) | Signed updates, with The Update Framework (TUF) |

The Texzel server will join them with the first public release. Until then the apps have no server to connect to.

Questions: [hello@texzel.com](mailto:hello@texzel.com). Security: [security@texzel.com](mailto:security@texzel.com).
