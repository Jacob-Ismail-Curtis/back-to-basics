# Intro

- Programs written in JavaScript are called **scripts**.
- The official specification for JavaScript is **ECMAScript**.
- JavaScript can run:
  - In the **browser**
  - On a **server**
  - On any device that has a **JavaScript engine**

- Browsers contain an embedded engine called a **JavaScript Virtual Machine**.
  - **V8** – Chrome, Edge
  - **SpiderMonkey** – Firefox

## How JavaScript Engines Work

1. The engine (embedded in the browser) **parses the script**.
2. The script is **compiled to machine code**.
3. The machine code **runs very fast**.

---

# JavaScript in the Browser

Modern JavaScript is a **safe programming language**.  
It does **not provide low-level access to memory or the CPU**.

JavaScript capabilities depend heavily on the **environment it runs in**.

Example:
- **Node.js** allows JavaScript to:
  - Read and write files
  - Perform network requests
  - Access system resources

## What JavaScript Can Do in the Browser

JavaScript can manipulate the webpage and interact with users and servers.

Examples:

- Modify the webpage
  - Add new HTML to the page
  - Change existing content
  - Modify styles

- React to user actions
  - Mouse clicks
  - Pointer movement
  - Key presses

- Communicate with servers
  - Send network requests
  - Download and upload files

- Work with browser data
  - Get and set cookies
  - Ask questions to visitors
  - Store client-side data (Local Storage)

---

## What JavaScript Cannot Do

Restrictions exist to **protect user safety**.

JavaScript in the browser cannot:

- Read or write arbitrary files on the user's computer
- Execute programs
- Access operating system functions directly

Additional restrictions:

- Access to **microphone or camera** requires **user permission**
- **Different browser tabs are isolated** and cannot directly access each other

---

## Why JavaScript is Unique in Browsers

JavaScript is the **only browser technology** that has all three of these features:

- Full integration with **HTML and CSS**
- Simple things can be done **easily**
- Supported by **all major browsers** and enabled **by default**