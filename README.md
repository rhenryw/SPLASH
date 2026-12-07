> [!IMPORTANT]
> SPLASHv2 is out at [SPLASH.best](https://splash.best), but this remains up at [classic.splash.best](https://classic.splash.best/). SPLASHv1 is no longer actively updated. Thank you guys!

<p align="center">
  <img src="logo.svg" alt="SPLASH logo" width="220">
</p>
<h2 align="center">
  root@splash:~$ a modern web proxy
</h2>

![Discord](https://img.shields.io/discord/1345600742513311744?style=for-the-badge&logo=discord&logoColor=%235865F2&label=Join%20the%20discord!&color=%235865F2&link=https%3A%2F%2Fdiscord.gg%2Fn5AfXS5eTP)


> [!NOTE]
> I am currently working on SPLASHv2, so updates here may be slow or not happen. Quality updates to fix critical bugs will still be applied.


SPLASH - **S**ecure **P**roxy for **L**ive **A**udiovisual **SH**ell

SPLASH is a modern web proxy with a user interface similar to a terminal.

For a list of commands, run `help`.

You can also inject links by adding `/#inject={url}` after the base url

> [!TIP]
> SPLASH supports many common command hotkeys, such as `ctrl` + `c` for close proccess, and `ctrl` + `d` and `exit` for immediate exit. You may open an issue at any time to suggest more commands and hotkeys.

## Development

Use Vite: `npx vite`, `bunx vite`, or `deno run npm:vite` whichever floats your boat

## Deploy yourself

> [!NOTE]
> Deployment config files for each provider are included in this repo.

I recommend Netlify or Render:
</br>

[![Deploy to Netlify](https://binbashbanana.github.io/deploy-buttons/buttons/remade/netlify.svg)](https://app.netlify.com/start/deploy?repository=https://github.com/rhenryw/SPLASH)

</br>

[![Deploy to Render](https://binbashbanana.github.io/deploy-buttons/buttons/remade/render.svg)](https://render.com/deploy?repo=https://github.com/rhenryw/SPLASH)

or:

[![Deploy to Heroku](https://binbashbanana.github.io/deploy-buttons/buttons/remade/heroku.svg)](https://heroku.com/deploy/?template=https://github.com/rhenryw/SPLASH)
[![Run on Replit](https://binbashbanana.github.io/deploy-buttons/buttons/remade/replit.svg)](https://replit.com/github/rhenryw/SPLASH)
[![Deploy to Amplify Console](https://binbashbanana.github.io/deploy-buttons/buttons/remade/amplifyconsole.svg)](https://console.aws.amazon.com/amplify/home#/deploy?repo=https://github.com/rhenryw/SPLASH)
[![Run on Google Cloud](https://binbashbanana.github.io/deploy-buttons/buttons/remade/googlecloud.svg)](https://deploy.cloud.run/?git_repo=https://github.com/rhenryw/SPLASH)
[![Deploy to Oracle Cloud](https://binbashbanana.github.io/deploy-buttons/buttons/remade/oraclecloud.svg)](https://cloud.oracle.com/resourcemanager/stacks/create?zipUrl=https://github.com/rhenryw/SPLASH/archive/refs/heads/main.zip)
[![Deploy on Railway](https://binbashbanana.github.io/deploy-buttons/buttons/remade/railway.svg)](https://railway.app/new/template?template=https://github.com/rhenryw/SPLASH)
[![Deploy to Koyeb](https://binbashbanana.github.io/deploy-buttons/buttons/remade/koyeb.svg)](https://app.koyeb.com/deploy?type=git&repository=github.com/rhenryw/SPLASH&branch=main&name=SPLASH)

> [!NOTE]
> You can also deploy to a VPS in one click with [SPLASHP](https://github.com/rhenryw/SPLASHP), a reverse proxied version for super easy deployment.

---
FAQ
---

> Q: What are `splash.guard.js` and `ghost.js`? Why are they obfuscated?

**A:** `splash.guard.js` is an on-demand obfuscation to prevent reading from certain filters, it is obfuscated as it cannot obfuscate itself and therefore could be detected without obfuscation. It is heavily based on [HTML-Guard](https://github.com/DosX-dev/HTML-Guard) by [DosX](https://github.com/DosX-dev). `ghost.js` is a custom anti-DeleDao system, and is obfuscator to, again, avoid detection and patching.

> Q: How can I get to games? Are there any?

**A:** Games you can view by typing `games`, however there are only like three as I am waiting until v2 to work on the game libary.

> Q: What do I do if I need help with something?

**A:** Either join the [Discord Server](https://discord.gg/n5AfXS5eTP) and open a support ticket (response time of <8 hours), or open an Issue here in the repo (response time of ~24 hours)

---
Contributing
---
See [CONTRIBUTING.md](https://github.com/rhenryw/SPLASH/blob/main/CONTRIBUTING.md)

[credits](https://github.com/rhenryw/SPLASH/blob/main/credits.md)

[games](https://github.com/rhenryw/SPLASHGames) - games are done like this for faster static loading.

[todo](https://github.com/rhenryw/SPLASH/blob/main/todo.md) - not everything I want to do but some stuff

[deployWisp](https://github.com/rhenryw/deployRay) was used to create the WISP server (`wss://wisp.rhw.one/wisp/`) that SPLASH uses.
e
