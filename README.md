# Dumble (v2.5)

## Introduction
Dumble is a Puppeteer-based script that runs in a Node.js environment through CMD for only for exam suite security testing.

## Features

- Screen freeze (teacher not notified for leaving the exam website or fullscreen)
- Simulated input for faking exam presence
- Built-in ChatGPT button on the bottom right corner (🟢)
- Works on most exam sites without an safe exam browser environment app.

## Supported Devices
Desktop PCs or Laptops running **Windows 10 or newer** are supported. Note: this tool might not work accordingly on all devices.
Fixes: 
- Use --verbose mode
- Update node.js and git

## Requirements

- [Node.js (v16 or later recommended)](https://nodejs.org/en/download)

- Administrator privileges for the machine you prefer installing this tool to


## Installation (cmd)

**1. Clone the repository:**

<pre>git clone https://github.com/bunsybuns123/dumble.git</pre>

**OR**

Download the repository to your preferred path and open a terminal there.


**2. Install the required packages:**

<pre>npm install puppeteer puppeteer-extra puppeteer-extra-plugin-stealth</pre>

Fix vulnerabilities when prompted:
<pre>npm audit fix --force</pre>

## Usage

**<pre>Usage:**
node dumble [args]


**Arguments:**
        --verbose    Verbose output
</pre>

<img width="1498" height="777" alt="image" src="https://github.com/user-attachments/assets/ab5804e5-7a40-4241-90fe-954faa704460" />

## Bug fixes for annoying bugs

**Node version not up to date**
<pre>winget install --id Schniz.fnm --exact --scope user --accept-source-agreements --accept-package-agreements</pre>

- Close cmd, open again and and run this:

<pre>FOR /f "tokens=*" %z IN ('fnm env --shell cmd') DO CALL %z
fnm install 24
fnm default 24
fnm use 24
node -v</pre>

**Just install the project**
<pre>npm install</pre>


## Disclaimer

I completely aknowledge that this tool is vibecoded so do not come at me saying I'm a skiddo. This tool was made for utility, not to praise that I am a prestigious coder. This tool is for **educational and testing purposes only.** I am not responsible for any consequences that may occur to using this tool.








