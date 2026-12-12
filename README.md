# Support Ticketing Demo

[Try the interactive demo on Mansi Sharma’s portfolio](https://mansiisharmaa.github.io/myportfolio/#ticketing-demo)

The original Python ticketing system is a private internal project built at 99 Marketing Services. This repository contains the public portfolio demo, a standalone browser implementation of the workflow. It uses fictional records.

## Try the workflow

1. Create a ticket with a sample subject and optional description. The demo assigns it an ID and sets its status to **Open**.
2. Select a ticket and change its status to **In progress** or **Resolved**.
3. Check the timestamped activity history. Reload the page to see the ticket and its updates persist in the same browser.
4. Select **Reset demo** to clear your tickets and restore the original sample ticket and its history.

This demo uses HTML, CSS, and JavaScript. Ticket data stays in browser storage. The demo has no server or account setup.

## Run locally

Serve the repository folder over HTTP, then open the local address printed by the server. For example:

```sh
python -m http.server 8000
```

Open `http://localhost:8000/`. Use fictional information in all demo fields.
