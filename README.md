# Dumble (v2.5)

## Important message

This tool is outdated and has a lot of errors. ❌ Use [dumble-ui](https://www.github.com/bunsybuns123/dumble-ui) instead. It's way simpler, efficient and mostly error-free.

## Introduction
Dumble is a Puppeteer-based script that runs in a Node.js environment through CMD only for exam suite security testing.

## Features

- Screen freeze (teacher not notified for leaving the exam website or fullscreen)
- Simulated input for faking exam presence
- Built-in ChatGPT button on the bottom right corner (🟢)
- Works on most exam sites without an safe exam browser environment app
- **Big** note: this tool doesn't protect from live screen viewing. If you are sharing your screen via Chrome, the teacher can still see the screen and its history.

## Supported Devices
Desktop PCs or Laptops running **Windows 10 or newer** are supported. Note: this tool might not work accordingly on all devices and is also dependent on your organization's policies in executing commands via cmd.
Fixes: 
- Use --verbose mode
- Take a look at the actual bug fixes section.

## Requirements

- [Node.js (v16 or later recommended)](https://nodejs.org/en/download) (Use school provided node.js if you can. Follow the tutorial "Node version not up to date" in the bug fixes section to setup without admin privileges.)


## Installation (cmd)

**1. Clone the repository:**

<pre>git clone https://github.com/bunsybuns123/dumble.git</pre>

**OR**

Download the release to your preferred path and open a terminal there. (if you are on a school/organization computer without admin)


**2. Install the required packages:**

<pre>npm install puppeteer puppeteer-extra puppeteer-extra-plugin-stealth</pre>

Fix vulnerabilities when prompted:
<pre>npm audit fix --force</pre>

## Usage

**<pre>Usage:**
node dumble

**Note:** remember to put the start of the URL too: 
<pre>https://www.-></pre>


**Arguments:**
        --verbose    Verbose output
</pre>

## UI preview

<img width="1498" height="777" alt="image" src="https://github.com/user-attachments/assets/ab5804e5-7a40-4241-90fe-954faa704460" />

## Student view example in running exam

<img width="1440" height="852" alt="Demonstration" src="https://github.com/user-attachments/assets/79a63bd0-d036-45b3-9077-f18667d10125" />

## Teacher view example while monitoring (note that the messages on this example do not give out a notification)

<img width="1440" height="804" alt="Demonstration2" src="https://github.com/user-attachments/assets/72feeedc-6dc6-44fa-b2ef-df5ac3df0099" />


## Bug fixes for annoying bugs (if you do not know what you are doing just paste these)

**Most common bug fix (just use verbose mode)**

- Launch the tool with --verbose in the end.

<pre>node dumble --verbose</pre>

**Fix vulnerabilities in puppeteer**

<pre>npm audit fix --force</pre>

**Node version not up to date**
<pre>winget install --id Schniz.fnm --exact --scope user --accept-source-agreements --accept-package-agreements</pre>

- Close cmd, open again and and run this:

<pre>FOR /f "tokens=*" %z IN ('fnm env --shell cmd') DO CALL %z
fnm install 24
fnm default 24
fnm use 24
node -v</pre>

**puppeteer browser not installed correctly**
<pre>npx puppeteer browsers install chrome</pre>

**Just install the project**
<pre>npm install</pre>


## Disclaimer

I completely aknowledge that this tool is vibecoded so do not come at me saying I'm a skiddo. This tool was made for utility, not to praise that I am a prestigious coder. This tool is for **educational and testing purposes only.** I am not responsible for any consequences that may occur from using this tool.








