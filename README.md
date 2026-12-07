# Brote

**Recover a damaged or incomplete BIP39 seed phrase. Everything happens on your computer.**

*Recupera una frase semilla BIP39 dañada o incompleta. Todo ocurre en tu ordenador.* (Español abajo.)

Website: [alejandrocordon.com/brote](https://alejandrocordon.com/brote/). This repository only hosts the downloadable builds of Brote. Get the latest version from [Releases](https://github.com/alejandrocordon/brote/releases/latest).

## Privacy first

Brote runs entirely locally. It does not connect to the internet unless you ask it to, and only for one thing: checking the balance of some addresses (sent to blockchain.info), never your phrase. Your words, your searches and your history never leave your machine.

A tool like this is only as safe as the computer it runs on. If your machine is compromised, by malware or a keylogger, none of this protects you. Use it on a computer you trust, ideally offline, and at your own risk. Brote is provided as is, without warranty.

## What it does

- Missing or doubtful words, or fragments of them: the first letters, the last letters, or a blank when nothing is left.
- The almost-right phrase: one word miscopied, two words swapped, words out of order, or a list of passphrase guesses.
- Always checked against something you already know: an address (whole or a fragment) or the wallet's xpub/ypub/zpub.
- Long searches can be paused and resumed.

Brote is not a way to find bitcoin fast. It works because you already have almost the whole phrase and an address. Guessing someone else's phrase is not feasible, with this or any other tool.

## Install (macOS)

1. Download and unzip `Brote-vX.Y.Z-macos.zip` from Releases.
2. Drag Brote to Applications.
3. First launch: right-click, then Open (once). The app is signed ad hoc, not notarized, so Gatekeeper asks for confirmation.

Universal build (Intel and Apple Silicon). Each release lists the SHA-256 of its zip so you can check the download.

---

## Español

Web: [alejandrocordon.com/brote/es](https://alejandrocordon.com/brote/es/). Este repositorio solo aloja las versiones descargables de Brote. Descarga la última desde [Releases](https://github.com/alejandrocordon/brote/releases/latest).

### Lo primero, la privacidad

Brote funciona entero en tu ordenador. No se conecta a internet salvo que se lo pidas, y solo para una cosa: consultar el saldo de unas direcciones (se envían a blockchain.info), nunca tu frase. Tus palabras, tus búsquedas y tu historial no salen de tu máquina.

Una herramienta así es tan segura como el ordenador en el que corre. Si tu equipo está comprometido, con un virus o un programa que registra lo que escribes, nada de esto te protege. Úsala en un equipo de confianza, mejor sin conexión, y bajo tu propia responsabilidad. Brote se ofrece tal cual, sin garantía.

### Instalación (macOS)

1. Descarga y descomprime `Brote-vX.Y.Z-macos.zip` desde Releases.
2. Arrastra Brote a Aplicaciones.
3. Primer arranque: clic derecho y Abrir (una vez). Está firmada ad hoc, no notarizada, así que Gatekeeper pide confirmación.

Brote no sirve para encontrar bitcoin rápido. Funciona porque ya tienes casi toda la frase y una dirección.
