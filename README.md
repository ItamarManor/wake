# wake

Keep your Mac awake for a specified duration, from the command line.

## Usage

```
wake           # Stay awake indefinitely (Ctrl+C to stop)
wake 2h        # Stay awake for 2 hours
wake 45m       # Stay awake for 45 minutes
wake 300       # Stay awake for 300 seconds
```

## How it works

`wake` uses macOS's built-in `caffeinate` to prevent your Mac from sleeping. It provides periodic countdown updates so you know how much time is left.

## Installation

Copy the `wake` script to somewhere in your `$PATH`:

```bash
chmod +x wake
sudo cp wake /usr/local/bin/wake
```

## Author

Itamar Manor
