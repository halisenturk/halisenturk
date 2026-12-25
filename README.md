# Hi, I'm Halis Şentürk 👋

**Looking for a role in systems, networks or cybersecurity** · Haguenau, France · French, English and Turkish

I learn on a real machine: a Linux server at home that runs day and night. I monitor it, back it up, break it and repair it.
Almost everything below runs on it or was built on it. On 6 December 2026 I rebuilt the whole server on an empty machine, from its backups and my
own notes: **3 hours 15 minutes, and twelve gaps found in the instructions.**

**[The same projects, told step by step](https://halisenturk.github.io/en/homelab/)**, with diagrams and what went wrong. I am also a freelance graphic
designer: that is the [rest of the site](https://halisenturk.github.io/en/) (temporary address).

## What I have built

```mermaid
flowchart TB
  subgraph S["🖥️ One home server"]
    direction LR
    H["<b>homelab</b><br/>network · monitoring · backups"]
    A["<b>claude-code-autopilot</b><br/>six assistants, day and night"]
  end
  S --> J["<b>job-search-assistant</b><br/>find, score, follow up"]
  S --> N["<b>npcwire-site</b><br/>guide site, three languages"]
  S --> V["<b>npcwire-studio</b><br/>videos from two text files"]
  S --> D["<b>deliberations</b><br/>drafting tool, encrypted"]
  S --> W["<b>webinsertion-studio</b><br/>3D mock-ups by code"]
  S --> L["<b>learn</b><br/>lessons from my own projects"]
  N <--> V
  P["💻 <b>laptop-fixes</b><br/>small repairs for a Linux desktop"]
```

### Systems and networks

| | |
|---|---|
| [**homelab**](https://github.com/halisenturk/homelab) | A small production environment on an old laptop. Private network with HTTPS names and no open port on the router, four layers of monitoring (one from outside the house), three backup copies every night, a [maintenance script with a way back](https://github.com/halisenturk/homelab#maintenance-that-cannot-surprise-me), and [write-ups of what went wrong](https://github.com/halisenturk/homelab/blob/main/docs/lessons-learned.md). <br/>`Docker` `Caddy` `Tailscale` `ufw` `Prometheus` `Grafana` `restic` `systemd` `KVM` |
| [**claude-code-autopilot**](https://github.com/halisenturk/claude-code-autopilot) | Six AI coding sessions as systemd services, with an automatic handover every evening. Includes the bug that stayed silent for two weeks, and the tests that came after it. <br/>`Bash` `systemd` `Python` |
| [**laptop-fixes**](https://github.com/halisenturk/laptop-fixes) | Two small tools for a Linux desktop, for things that failed in silence: a cloud folder that was simply empty, and a screen lock that follows the power plug. Tested without real hardware or accounts. <br/>`Bash` `systemd` `D-Bus` `rclone` |

### A tool you can install

| | |
|---|---|
| [**job-search-assistant**](https://github.com/halisenturk/job-search-assistant) | A plugin for Claude Code: collects job postings, merges the copies, scores them against **your** profile and shows three tasks a day. Your data stays on your computer, and it never applies for you. <br/>`Python` `SQLite` `Claude Code plugin` |

### Products and their machinery

| | |
|---|---|
| [**npcwire-site**](https://github.com/halisenturk/npcwire-site) | [npcwire.com](https://npcwire.com), a guide site in three languages: the newsroom behind it, the checks that block a bad deploy, seven interactive tools for the readers. <br/>`Astro` `TypeScript` `Cloudflare Workers` `Claude API` |
| [**npcwire-studio**](https://github.com/halisenturk/npcwire-studio) | A video studio without editing software: every frame is calculated, a second model checks the voice, a radar finds the topics. About 490,000 views in 34 days. <br/>`Node.js` `ffmpeg` `Qwen3-TTS` `Whisper` |
| [**deliberations**](https://github.com/halisenturk/deliberations) | A drafting assistant for municipal decisions. It marks what it does not know, and stored records can only be opened with the user's password. Tested in a real browser with the connection cut halfway. <br/>`FastAPI` `SQLite` `AES-256-GCM` `Claude API` |
| [**webinsertion-studio**](https://github.com/halisenturk/webinsertion-studio) | The tools behind my design portfolio: true-size 3D mock-ups in Python, diagrams without a library, screenshots without a dependency. <br/>`Blender` `Python` `TypeScript` |
| [**learn**](https://github.com/halisenturk/learn) | Short lessons from my own projects, then questions at the right time. Because using a tool is not the same as being able to explain it. <br/>`FastAPI` `SQLite` `Docker` |

## How I work

- **Written down as I go:** what, why, how it works. The recovery drill was done with those notes and the backups, nothing else.
- **Checked, not assumed.** A backup counts once it has been restored. A repair counts once it has survived what broke it.
- **With AI, and openly.** Claude Code, an AI assistant, writes much of the code. The needs, the rules, the decisions, every administrator command
  and the final check are mine.

---

## 🇫🇷 En français

**Je cherche un poste dans les systèmes, les réseaux ou la cybersécurité** · Haguenau · français, anglais et turc

J'apprends sur une vraie machine : un serveur Linux à la maison, allumé jour et nuit, que je surveille, sauvegarde, casse et répare. Le 6 décembre 2026,
je l'ai reconstruit sur une machine vide à partir de mes sauvegardes et de mes notes : 3 h 15, et douze manques trouvés dans la procédure.

Presque tout ce qui est présenté ici tourne dessus ou y a été construit : la supervision et les sauvegardes, un assistant de recherche d'emploi que chacun peut
installer, un site en trois langues, un studio vidéo entièrement écrit en code, un outil de rédaction chiffré. Chaque projet a un résumé en français.

Je travaille avec Claude Code, une IA qui écrit une grande partie du code. Les besoins, les règles, les décisions, les commandes administrateur et la
vérification finale sont à moi. Je suis aussi graphiste indépendant.

**[Les mêmes projets, racontés étape par étape](https://halisenturk.github.io/homelab/)** · [mon portfolio](https://halisenturk.github.io) (adresse provisoire)
