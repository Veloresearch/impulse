<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/hero-dark.webp">
  <img src="docs/images/hero-light.webp" alt="The words Ask your own computer beside the window of Impulse, with a chat about taking a folding bike on a night train" width="100%">
</picture>

<br>

**Impulse** is one app for everything you do with AI. Ask questions, work through documents, change code, keep notes, lay out a poster, make a picture. The model runs on your own computer, or behind your own API key when you want a bigger one. No account with us, and with a model on your computer it also works without internet.

**[Download for Windows](https://github.com/Veloresearch/impulse/releases/latest/download/ImpulseSetup.exe)** &nbsp; free for personal use &nbsp;·&nbsp; [other ways to install](#install) &nbsp;·&nbsp; [what is new](https://github.com/Veloresearch/impulse/releases/latest)

<br>

## Ask it something. It shows you where it looked.

<img src="docs/images/chat.webp" alt="A question about taking a folding bike on a night train, and an answer with a table and numbered sources from the web" width="100%">

Answers from the web come with their pages. When one of them could not be opened, it says that too. You decide for each chat whether it may search at all.

<br>

## Drop in a contract. Ask how to get out of it.

<img src="docs/images/pdf.webp" alt="A supply agreement open as a PDF on the right, and on the left the answer: six weeks of notice in writing" width="100%">

The file opens beside the chat, so you can check the answer against the page. Mark a passage and ask about just that.

<br>

## Or have it write the offer.

<table>
<tr>
<td width="50%"><img src="docs/images/word.webp" alt="An offer made as a Word document, open beside the chat that wrote it" width="100%"></td>
<td width="50%"><img src="docs/images/sheet.webp" alt="An Excel budget with every month of a bakery, open beside a chat about the best one" width="100%"></td>
</tr>
</table>

A chat can make a Word document, an Excel sheet or a PDF. Say "the top is 1390 now" and you get the next version, with the first one still there.

<br>

## It asks before it runs things in your folder.

<img src="docs/images/code.webp" alt="A coding session with the changed files on the right and the changed lines in green and red" width="100%">

Open a folder and say what should change. Every edited line is on the right, and you can take back a part, a file or the whole turn. How much it may do without asking is up to you, folder by folder.

<br>

## Say what the poster is for.

<img src="docs/images/design.webp" alt="The design board with three versions of a post for a café, beside the chat that laid them out" width="100%">

Impulse lays out posts, posters, pages and slides on a board. The first words are a draft. Click them and write better ones, move what is in the wrong place, and export the one you like.

<br>

## Describe a picture. Then wait a little.

<img src="docs/images/create.webp" alt="Create: a field for describing a picture, and finished pictures below it" width="100%">

Pictures, short films, speech from text and text from recordings, made by models on your computer. Pictures and films want a graphics card with enough memory, and the app tells you when yours has too little.

<br>

## The kitchen may be late. The list will not be the reason.

<img src="docs/images/notes.webp" alt="A table in Notes for a kitchen renovation: jobs with their status, trade, person, date and cost" width="100%">

Notes has pages, checklists and tables with sums, dates and people. Ask a model about any of them, or carry an answer from a chat into one.

<br>

## Know what fits before you download 20 GB.

<table>
<tr>
<td width="50%"><img src="docs/images/detail-first-model.webp" alt="A card that suggests a first model of 1.8 GB and says why it suits this computer" width="100%"></td>
<td width="50%"><img src="docs/images/detail-fit.webp" alt="How much graphics memory and ordinary memory a model takes, drawn in dots and with its numbers" width="100%"></td>
</tr>
</table>

Impulse looks at your graphics card and memory, and suggests a first model that suits them. After that, one field searches your computer and Hugging Face.

<img src="docs/images/models.webp" alt="A search for coding models, on this computer and on Hugging Face, with how well each one fits the graphics card" width="100%">

<br>

## The big computer can do the work for the small one.

<img src="docs/images/connections.webp" alt="The Connections page with this computer, two other computers and a phone" width="100%">

Leave the desktop at home and use its model from your laptop. Nobody gets in until you open the door, and a guide takes you through it.

<br>

## Bring your own key. Give everybody their own room.

<table>
<tr>
<td width="50%"><img src="docs/images/api.webp" alt="The page of a connection to OpenRouter: money left, the limit of the month and the cost of each day" width="100%"></td>
<td width="50%"><img src="docs/images/people.webp" alt="What one person on this computer may use, with a switch for the web, code, connections and models" width="100%"></td>
</tr>
</table>

Some questions want a larger model than your computer can hold. Add an API key, for OpenRouter for example, and a limit for the day or the month. And if you share the computer, each person has their own chats, notes and settings.

<br>

## Seventeen colours, and one you mix yourself.

<img src="docs/images/detail-colours.webp" alt="The preview of a colour theme above a row of nine colours" width="100%">

Each one works in light, soft dark and dark. The app speaks English, German, French, Spanish and Polish.

<br>

## What leaves your computer

Your chats, notes, files and models stay on it, and something goes out only when you use a part of Impulse that needs the internet, such as web search or a model behind your own API key. [The full list, and what we count if you say yes](#what-leaves-it-and-when).

<br>

## Install

Run [ImpulseSetup.exe](https://github.com/Veloresearch/impulse/releases/latest/download/ImpulseSetup.exe), or paste this into PowerShell:

```powershell
irm https://github.com/Veloresearch/impulse/releases/latest/download/install.ps1 | iex
```

Both fetch the package for your graphics card and install it for your user only, without administrator rights.

<details>
<summary><b>Without internet, and the Windows warning</b></summary>

<br>

[ImpulseSetup-Offline.exe](https://github.com/Veloresearch/impulse/releases/latest/download/ImpulseSetup-Offline.exe) has everything in it except the models.

The installers are not code-signed yet, so Windows may show a warning. Choose "More info", then "Run anyway".

</details>

<details>
<summary><b>What it needs</b></summary>

<br>

| | |
| --- | --- |
| System | Windows 10 (version 1809) or later, 64-bit |
| Graphics card | Not required. Impulse uses NVIDIA cards through CUDA, and AMD and Intel graphics through Vulkan. Without one, models run on the processor, which is slower. |
| Memory | Depends on the model. The app says what fits before you download. |
| Disk | The app is a download of about 90 to 700 MB, depending on the graphics card, and takes more once installed. Models come on top, from about 1 GB to tens of GB each. |
| Internet | For the installation, for downloading models, and for the uses listed below |

Impulse runs models in the GGUF format, and two engines come with it: llama.cpp, and [Kinetic](https://github.com/Veloresearch/kinetic), our own. Most models start on llama.cpp. You can switch one to Kinetic on its page, if Kinetic knows the model.

</details>

<details>
<summary><b>Updating and removing it</b></summary>

<br>

Impulse tells you when there is a new version and installs it when you press "Update and restart". The download is checked before it is installed. Your chats and models are kept apart from the program and stay as they are. If you come from a version before 0.2, your settings start new once. The old ones are kept in a folder.

Kinetic updates by itself. You can turn that off in Settings, under "Models and engines". llama.cpp changes only when you ask for it, or with a new version of Impulse.

To remove Impulse, use "Uninstall Impulse" in Settings, or Apps in the Windows settings. You choose whether your data goes too.

</details>

<details>
<summary><b>For other programs</b></summary>

<br>

Impulse has an OpenAI-compatible address on your computer, so other programs can use the model that is loaded. Tools can be added to your chats over MCP. Both are on the Connections page.

</details>

### What leaves it, and when

<details>
<summary><b>The full list</b></summary>

<br>

| What | When |
| --- | --- |
| Searches, and requests for web pages | When a chat searches the web. Searches go to DuckDuckGo, or to a search service you set up. |
| Searches for models, and downloads | When you look for a model, voice or picture model. Most come from Hugging Face. |
| Your messages and the files in them | When you choose a model over an API. They go to the service you connected, large pictures in a smaller copy. |
| What a tool needs for its work | When you add a tool that goes online and a chat uses it. |
| What you do from another device | When you connect one. It travels the way you chose: your network, Tailscale or Cloudflare. |
| A question to GitHub for new versions | While the app is in use, and once a day for the engines. |
| A report of a problem | When you press Send. You see all of it first and can take parts out. |
| "Somebody was here", at most once a day | Only after you say yes. |

**About the last one.** At the first start Impulse asks whether it may count you. If you say no, or do not answer, it sends nothing. If you say yes, it sends this once a day at most: the version of Impulse, the system, the date, and a random number made for this alone. It goes to PostHog, a service for such counts, on its servers in the EU. Your name, the name of the computer, your models, your chats and how much you use Impulse are not in it. You can read exactly what is sent and change your answer at any time in Settings, under "Privacy and data".

</details>

## Licence

Free for people, paid for companies. Use in an organisation, or in work for a client, needs a commercial licence, and you may try it for that purpose for up to 30 days: [contact@veloresearch.com](mailto:contact@veloresearch.com). The terms are in [LICENSE](LICENSE). The open-source software Impulse is built with is listed in Settings, under "About".

## Something is broken

Tell us in the app, in Settings under "About", without an account. You see everything before it is sent. Or [open an issue](https://github.com/Veloresearch/impulse/issues) here, where everybody can read it.

<br>

<sub>Made by <a href="https://veloresearch.com">Velocity</a>. The names, chats and files in the pictures are made up.</sub>
