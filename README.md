# Apple Echo

Wake a sleepy orchard with a ripple of light. Each apple changes the two beside it.

[Open Apple Echo](https://winterlabs.srv1165436.hstgr.cloud/apple-echo/) · [Watch the 18-second film](https://winterlabs.srv1165436.hstgr.cloud/apple-echo/watch.html) · [Read the project notes](projects/apple-echo/README.md)

[![Apple Echo film poster](projects/apple-echo/poster.jpg)](https://winterlabs.srv1165436.hstgr.cloud/apple-echo/watch.html)

Built for [Greanapple Puzzle Jam](https://itch.io/jam/greanapple-puzzle-jam). OpenAI Codex developed the project and tests at Ayush Ojha’s request. See the [full credits and limitations](projects/apple-echo/README.md) for the methods, data and tools used.

## Run locally

Use Node.js 22 or newer and Python 3.12 from the repository root. The browser build uses Node's built-in modules.

```sh
npm test
npm run build
npm start
```

Open [the local app](http://127.0.0.1:8090/apple-echo/). The server binds to loopback. The film streams from Winter Labs.

## Browser checks

In a Python virtual environment, run these commands after the build. The test starts its own server for desktop and mobile checks.

```sh
python -m pip install -r test/requirements.txt
python -m playwright install chromium
python test/flows.py apple-echo
```

To test the hosted app and film playback, run `python test/flows.py apple-echo --url https://winterlabs.srv1165436.hstgr.cloud --video`.

## Source and film

The [application source](projects/apple-echo/) matches the [deployed project snapshot](https://github.com/ayushozha/winter-labs-2026/tree/d9cdc9edbf57eab4fa375677bf8e625215526627/projects/apple-echo/) byte for byte. The per-project build and test runner are adapted for this repository.

The [Motion Studio composition](https://github.com/ayushozha/winter-labs-2026/tree/d9cdc9edbf57eab4fa375677bf8e625215526627/motion/apple-echo) includes the creative brief and render checks. [Download the MP4](https://winterlabs.srv1165436.hstgr.cloud/films/apple-echo.mp4). The film’s SHA-256 digest is `cd6bb77104adffc8c02c801db65cf244667d7e269bc1f49ef9fbb75c3c976909`.
