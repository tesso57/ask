# pi-ask-user-async

A Pi extension that lets the agent ask multiple-choice questions. Users can select an option or type an answer. Synchronous questions wait for a reply. Asynchronous questions let the agent continue independent work.

## Installation

Install the Pi package from GitHub.

```sh
pi install git:github.com/tesso57/ask
```

To try a local checkout, run the following in this directory.

```sh
pi -e ./extensions/index.ts
```

Tested with Pi 1.5.0. Questions appear when the model calls `ask_user`. Ordinary user input works as usual.

## Usage

Tell the agent when you want it to ask a multiple-choice question. In the terminal, use the arrow keys and Enter to choose an option, or start typing while the options are visible and press Enter to submit. While typing, Escape clears the input and returns to the options. Press Escape again to cancel. In an RPC client, choose **Other (type your answer)**.

- **async** displays the pending question and returns immediately. The agent can continue work that does not depend on the answer. The widget above the chat input shows the latest question and all its options, wrapped to the terminal width. Use `/answer 1` with the displayed question number, or `/answer` to choose from a list. Use **Next** and **Previous** to change pages. Use `/ask-dismiss 1` to dismiss a question without answering or approving it. If the agent is busy, it receives the answer at the next opportunity. If idle, the answer starts a new turn.
- **sync** waits for a selection or typed answer. Use it when all remaining work needs the answer. Stopping the agent also closes the question dialog.

Escape and empty input leave a question unanswered. Questions and answers may contain tabs and newlines but no other terminal control characters. An async question remains pending until Pi accepts an answer or dismissal on the current branch. If delivery is interrupted before acceptance, retry with the same `/answer` command. Pi delivers answers and dismissals as custom messages and presents their text to the model as user input. This delivery path bypasses ordinary extension `input` hooks.

Pi saves async questions and delivery records in the session file and restores pending questions after reload or restart. Switching sessions or navigating the history tree displays pending questions from the selected branch. With `--no-session`, questions cannot be restored after restart.

In print/JSON mode or another environment without a UI, the tool reports that it cannot ask. RPC clients need support for notifications, widgets, commands, and selection dialogs. Clients should close obsolete dialogs when a session changes or a question is dismissed.

An async question can have a required answer if other work can proceed in the meantime. The model's instructions determine when to continue independent work and when to wait. The extension does not enforce that order.

## Development

Development uses Node.js 26.13.0 (LTS) from `.nvmrc`. Pi 1.5.0 requires Node.js 22.19.0 or later. CI tests both 26.13.0 and the 22.19.0 minimum.

```sh
nvm install
nvm use
npm ci
npm run typecheck
npm test
npm run check:package
npm run test:integration
```

`npm test` also checks that Pi can load the extension. `test:integration` uses Python 3 and a local mock model to exercise questions, answers, and dismissals through RPC and the terminal UI. Terminal tests require a Unix-style pseudo-terminal. Both suites run independently of live LLMs and the user's Pi configuration.
