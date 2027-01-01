# Eye Hospital Support Bot (demo)

![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white) ![WhatsApp](https://img.shields.io/badge/WhatsApp-25D366?style=flat-square&logo=whatsapp&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white)

🌐 [العربية](README.ar.md)

A Dockerized WhatsApp assistant built on whatsapp-web.js that gives hospital staff quick answers on procedures, sterilization steps and shift schedules, and sends the documents on request.

> ⚠️ **Demo version.** Hospital names, staff data, internal procedures and tokens were stripped or replaced with placeholders before publishing, so this repository shows the architecture and the interaction flow rather than a production deployment.

---

## Overview

The bot runs a headless Chromium through `whatsapp-web.js` with a local auth session, so the linked-device login survives restarts. Staff message the bot and pick from a numbered or keyword menu; the bot replies with the matching procedure text or sends a PDF through `MessageMedia`. An Express server keeps the process alive and exposes the container port, and an internet guard waits for connectivity before starting, which matters on a link that drops.

## Features

- **Menu navigation**, numeric and Arabic keyword matching (variations of تعقيم، استقبال، and similar) so staff do not need to remember exact wording.
- **Document delivery**, PDFs such as shift tables are sent as WhatsApp media through a buffer, not a link.
- **Connection guard**, `checkInternetAndStart()` pings out and retries every 10 seconds until the network is up before the client starts.
- **Session persistence**, `LocalAuth` keeps the WhatsApp session inside the container, so a restart does not need a new QR scan.
- **Docker packaging**, a Puppeteer base image with the Chromium sandbox flags needed to run as root in a container.
- **Express server** bound to a container port so the process stays supervised and can be health-checked.

## Tech Stack

| Area | Stack |
| :--- | :--- |
| Runtime | Node.js 18+ |
| WhatsApp | `whatsapp-web.js` 1.23 (Puppeteer 21) |
| Web | Express 4 |
| Linking | `qrcode-terminal` |
| Packaging | Docker (headless Chromium) |
| Platform | Ubuntu Server |

## How it works

1. A staff member messages the linked WhatsApp number.
2. The bot matches the message against the menu: a number, or an Arabic keyword such as تعقيم or استقبال.
3. It replies with the matching procedure text, or sends the document through `MessageMedia`.
4. `LocalAuth` keeps the session inside the container and Express keeps the process alive on the mapped port, so a restart does not need a new QR scan.

## Getting Started

### With Node.js

```bash
git clone https://github.com/mohamedalnatsh/Eyes_Hospital_Bot_Local.git
cd Eyes_Hospital_Bot_Local
npm install
npm start
```

A QR code prints in the terminal. On the phone: **WhatsApp → Linked devices → Link a device**, then scan it.

### With Docker

```bash
sudo docker build -f Dockerfile.txt -t eye-hospital-bot .
sudo docker run -d --name hospital-bot-instance -p 8080:8080 eye-hospital-bot
sudo docker logs -f hospital-bot-instance   # the QR code appears here
```

## Notes

Put the real documents next to `index.js` (for example `security.pdf`) and adjust the menu replies to your own procedures before running it for staff.

## Project Structure

```text
Eyes_Hospital_Bot_Local/
├── index.js          # client setup, internet guard, menu replies, media sending
├── package.json      # whatsapp-web.js, puppeteer, express, qrcode-terminal
├── Dockerfile.txt    # Puppeteer base image with the container flags
├── security.pdf      # sample document the bot can send
└── .gitignore
```

## Author

**Mohamed Abdalnabi (AL-Natsha)**, front-end and software developer.

- GitHub: [@mohamedalnatsh](https://github.com/mohamedalnatsh)
- Portfolio: [mohamedalnatsh.github.io/portfolio](https://mohamedalnatsh.github.io/portfolio/)
- Email: [mohamed.alnatsh@gmail.com](mailto:mohamed.alnatsh@gmail.com)

## License

No license file is included in this repository. Ask the author before reusing the code.
