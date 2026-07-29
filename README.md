# Wake

![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)
![macOS](https://img.shields.io/badge/platform-macOS-lightgrey)
![Shell](https://img.shields.io/badge/shell-bash-green)

> Keep your Mac awake — without fighting `caffeinate`.

macOS's built-in `caffeinate` is powerful but not fun or intuitive. You need to remember flags like `-di`, orchestrate `sleep` with background processes, or leave a terminal hanging. `wake` wraps it so you just say:

```
wake 2h     # stay awake for 2 hours
wake 45m    # stay awake for 45 minutes
wake 300    # stay awake for 300 seconds
wake        # stay awake until Ctrl+C
```

Progress updates every 5 minutes.

## How it works

- Parses human-friendly durations (`2h`, `45m`, `300`)
- Backgrounds a `sleep` process via `disown`
- Passes its PID to `caffeinate -di -w` — so caffeinate stays alive exactly as long as the timer
- Polls every 5 minutes for progress feedback

## Installation

```bash
chmod +x wake
sudo cp wake /usr/local/bin/wake
```

## License

MIT © Itamar Manor
