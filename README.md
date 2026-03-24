# claude-zsh-completion

Zsh tab completion for [Claude Code](https://code.claude.com) (`claude` CLI).

## Features

- Completes all subcommands: `auth`, `mcp`, `plugin`, `auto-mode`, `install`, `agents`, `doctor`, `setup-token`, `update`
- Completes all ~50 top-level flags with descriptions
- Nested subcommand completion (e.g. `claude mcp add`, `claude plugin marketplace`)
- Enum choices for `--effort`, `--permission-mode`, `--output-format`, `--input-format`
- Model name completion with aliases (`sonnet`, `opus`, `haiku`) and full names
- File/directory completion for path-type flags (`--system-prompt-file`, `--add-dir`, `--mcp-config`, etc.)
- Comma-separated completion for `--setting-sources`

## Installation

### Option A — System-wide (recommended)

```zsh
sudo cp _claude /usr/local/share/zsh/site-functions/_claude
autoload -U compinit && compinit
```

### Option B — Personal completions directory

```zsh
mkdir -p ~/.zsh/completions
cp _claude ~/.zsh/completions/_claude
```

Add to `~/.zshrc` **before** any `compinit` call:

```zsh
fpath=(~/.zsh/completions $fpath)
autoload -U compinit && compinit
```

### Option C — Oh My Zsh

Copy the file into Oh My Zsh's custom completions directory:

```zsh
cp _claude ~/.oh-my-zsh/completions/_claude
```

If that directory doesn't exist yet:

```zsh
mkdir -p ~/.oh-my-zsh/completions
cp _claude ~/.oh-my-zsh/completions/_claude
```

Oh My Zsh automatically adds `~/.oh-my-zsh/completions` to `$fpath` and calls `compinit`, so no changes to `~/.zshrc` are needed. Restart your shell to activate.

### Option D — Direct source

Add to `~/.zshrc`:

```zsh
source /path/to/claude-zsh-completion/_claude
```

## Usage

After installation, restart your shell or run `autoload -U compinit && compinit`, then:

```zsh
claude <TAB>               # show subcommands
claude --<TAB>             # show all flags
claude --model <TAB>       # show model aliases and full names
claude --permission-mode <TAB>  # show mode choices
claude --effort <TAB>      # show effort levels
claude mcp <TAB>           # show mcp subcommands
claude mcp add --<TAB>     # show mcp add flags
claude plugin <TAB>        # show plugin subcommands
claude auth login --<TAB>  # show login flags
```

## Compatibility

Based on Claude Code CLI as documented at <https://code.claude.com/docs/en/cli-reference>.
