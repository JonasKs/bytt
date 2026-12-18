# bytt

Switch between Claude Code accounts from the macOS menu bar. Check usage and
reset times for each account, or let bytt switch before you hit a limit.
Running Claude Code sessions usually pick up the change within 30 seconds.

Made for me, by agents. Feel free to use.

<p align="center">
  <img src="docs/images/bytt-menu-clock.png" width="420" alt="bytt menu showing account usage, reset times and Auto-Switch set to 95%">
</p>

## Get started

On an Apple Silicon Mac running macOS 14 or later, install bytt with Homebrew.

```sh
brew install --cask jonasks/tap/bytt
```

1. Open **Bytt** from Applications. It runs in the menu bar and opens at login.
2. Sign in to Claude Code. In the bytt menu, choose **Save the Current Login** or **Add Account…**.
3. For each additional account, run `/login` in Claude Code, sign in and save the new login in bytt.

> [!IMPORTANT]
> Use `/login` directly when adding another account. Running `/logout` first revokes
> the login you just saved.

To switch, open an account's submenu and choose **Switch to This Account**.
The checkmark shows which account is active.

## Auto-Switch

Auto-Switch is off by default. Turn it on in the menu to check usage immediately
and then every 10 minutes. When 5-hour or weekly usage reaches **90%**, bytt
looks for the account with the most room left. The screenshot shows a custom
threshold of 95%.

By default, bytt prefers accounts at or below 80% usage. If all accounts are
above 80%, the next account must have at least 10 percentage points more
quota left. That drops to 3 points when the active account runs out.

Use **Auto-Switch Settings** to set separate thresholds, include model-specific
limits, or adjust timing and notifications. To keep an account for manual use,
uncheck **Include in Auto-Switch** in its submenu.

## Menu bar

The percentage shows the active account's highest usage. The ring fills as you
use your quota. Its marker shows how much of the current period has elapsed.
Open the menu to see each limit. Green means you have room, orange means you're
near the threshold, and red means you've reached it.

Under **Menu Bar**, choose an icon, show the percentage only near a limit, or
hide bytt entirely. Auto-Switch keeps running while hidden. Open Bytt from
Spotlight or Applications to bring the icon back.

## Terminal

Run `bytt` for an interactive view. Navigate with the arrow keys or `hjkl`.
For a one-time preview of what Auto-Switch would do, run `bytt auto --once --dry-run`.

```sh
bytt list             # Show accounts, usage and account numbers
bytt list --json      # Print the same data as JSON
bytt add              # Save the current Claude Code login
bytt switch           # Pick the account with the most room left
bytt switch 2         # Choose an account by number
bytt switch anna@     # Match a unique part of an email address
bytt disable 2        # Exclude account 2 from Auto-Switch
bytt enable 2         # Include it again
bytt auto             # Run Auto-Switch in the terminal
bytt config           # Print the configuration file path
```

If two accounts share an email address, use the number from `bytt list`.

## Configuration

The menu and terminal share `~/.bytt/config.toml`. You can also edit it directly.

<details>
<summary>Default settings and available options</summary>

```toml
auto = false            # Enable Auto-Switch in the menu bar app
threshold = 90          # 5-hour usage percentage
# weekly_threshold = 95 # Uses threshold unless set separately
models = []             # Optional weekly limits, e.g. ["Fable"]
margin = 10             # Preferred gap below each threshold, in percentage points
interval = 600          # Seconds between checks
cooldown = 300          # Seconds between switches unless the account runs out
notify = true           # Show a macOS notification on switch
menubar = "usage"       # "usage", "icon" or "hidden"
icon = "ring"           # "ring", "badge", "arrows", "circle", "cycle", "gauge" or "none"
```

</details>

## Saved logins

bytt uses Claude Code's default profile. Custom `CLAUDE_CONFIG_DIR` profiles
aren't supported. Logins live in macOS Keychain under the service `bytt`.
Account details, cached usage and settings live in `~/.bytt`. bytt connects
only to Anthropic to verify accounts, check usage and renew logins.

When you switch, bytt saves the current login and updates Claude Code's Keychain
entry and the `oauthAccount` section of `~/.claude.json`. If bytt can't verify
the current login, it stops before overwriting it. Save it with `bytt add`.
Use `bytt switch --force` only if you're willing to discard the unsaved login.

Claude Code renews the active login. bytt renews saved logins for the other
accounts. If an account shows **needs a new login**, sign in with `/login`
in Claude Code and run `bytt add` again.

## Build from source

Install Rust and [just](https://just.systems). For the full checks, you'll also
need `cargo-deny`. Run these commands from the repository root.

```sh
just run list    # Run the CLI from source
just install     # Build Bytt.app, copy it to /Applications and open it
just check       # Run formatting checks, Clippy, tests and cargo-deny
```

## Uninstall

To delete saved logins, choose **Remove…** for each account in bytt before
uninstalling. This leaves the active Claude Code session signed in.

```sh
brew uninstall --cask bytt
```

To also remove local settings and cached account data, move `~/.bytt` to the Trash.

## License

[MIT](LICENSE)
