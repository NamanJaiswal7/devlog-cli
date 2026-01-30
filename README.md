# devlog-cli

A simple CLI tool to track your daily coding progress. Because I kept forgetting what I actually worked on by the end of the week.

## Why?

I wanted something dead simple to jot down what I did during the day. No fancy apps, no web interfaces - just a quick terminal command and done. Works offline, stores everything locally in SQLite.

## Installation

```bash
pip install devlog-cli
```

Or install from source:

```bash
git clone https://github.com/namankumar/devlog-cli.git
cd devlog-cli
pip install -e .
```

## Usage

### Add a log entry

```bash
devlog add Fixed the authentication bug in user login

# with a project tag
devlog add Refactored the API endpoints -p backend

# with tags
devlog add Setup CI pipeline -p devops -t "automation,github-actions"
```

### View recent entries

```bash
# show last 10 entries
devlog log

# show more
devlog log -n 20

# filter by project
devlog log -p backend

# just today
devlog log --today
```

### Other commands

```bash
# view a specific entry
devlog show 42

# delete an entry
devlog delete 42

# list all projects
devlog projects

# see your stats
devlog stats
```

## Where's the data stored?

Everything goes to `~/.devlog/devlog.db`. It's just SQLite so you can query it directly if you want.

## Development

```bash
# clone and install in dev mode
git clone https://github.com/namankumar/devlog-cli.git
cd devlog-cli
pip install -e .

# now you can run
devlog --help
```

## License

MIT - do whatever you want with it.
