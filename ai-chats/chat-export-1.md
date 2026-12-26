Add this content
You can use the following structure:
AI Chat Export 1 – FileSure Company Story
AI Tool: Claude AI
Conversation Link: https://chatgpt.com/share/6b2fe9db-a8b4-83ee-9547-bb2fc34429b7
Purpose of the Conversation
This conversation documents my interaction with Claude AI during the development of the FileSure Company Story project.
Original AI Conversation
Paste the complete conversation from the Claude shared chat here, including:
The task: build a CIN checker
Every Indian company has a 21-character Corporate Identity Number (CIN), for example L17110MH1973PLC019786. Every LLP has an LLPIN, for example AAA-1234. Build a web page where someone pastes a list of CINs and LLPINs, one per line, and gets back what each one means:

Valid or not (and if not, exactly what is wrong)
Company or LLP
Listed or unlisted
State
Year of incorporation
Company type (public, private, one-person company, government company, …)
Research the CIN format yourself. Then put the page online on any free host (GitHub Pages, Vercel, Netlify, …).
Your assignment is to build and deploy a CIN & LLPIN Checker as a publicly accessible website.

The good news is that we already prepared a static HTML/CSS/JavaScript version of this project in our earlier work. The selected GitHub repository is cin-llpin-checker.

1. Research: CIN format
A CIN contains exactly 21 characters.

Example: L17110MH1973PLC019786

Position

Value

Meaning

1

L

Listed

2–6

17110

Industry code

7–8

MH

Maharashtra

9–12

1973

Incorporation year

13–15

PLC

Public Limited Company

16–21

019786

ROC registration number

Other company type codes include:

PTC – Private Limited Company

PLC – Public Limited Company

OPC – One Person Company

GOI – Government of India company

SGC – State Government company

NPL – Section 8 company

FLC / FTC – Foreign company categories

Source: Government CIN format documentation.

2. LLPIN format
Example: AAA-1234

Part

Meaning

AAA

Three alphabetic characters

-

Separator

1234

Four digits

Important: LLPIN does not encode the state, incorporation year, listing status or company type. Those details require an MCA lookup. CIN and LLPIN format guide.

3. Website requirements
Your website should support:

Multiple CINs and LLPINs.

One identifier per line.

Valid/invalid status.

Exact validation error messages.

Company or LLP identification.

Listed/unlisted status for CIN.

State identification.

Incorporation year.

Company type.

Results displayed in a table.

CSV export.

4. Deployment using GitHub Pages
Selected hosting method GitHub Pages – Free.

Open Your GitHub repository.

Upload the index.html file into the main repository folder.

Open Settings → Pages.

Under Build and deployment, select:

Source: Deploy from a branch

Branch: main

Folder: / (root)

Click Save and wait for deployment.
Your public website will be available at:

https://chitikiyamuna-hub.github.io/cin-llpin-checker/

The URL above is the expected GitHub Pages address, not a confirmation that deployment has succeeded.

5. Important submission requirement
Your assignment also requires:

A publicly accessible working website.

GitHub repository containing the source code.

AI conversation share links.

Markdown exports of AI conversations inside an ai-chats folder in the repository.

A Loom video demonstrating the working website.

One important technical limitation: Your checker can validate identifier structure and decode embedded information. It cannot prove that a CIN or LLPIN is officially registered or currently active without checking MCA records.

Our next step: Let's finish publishing the existing project on GitHub Pages and verify that the website works publicly.


Note: This file contains the original AI conversation for project documentation and transparency.
