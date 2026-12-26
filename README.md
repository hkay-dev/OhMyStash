<p align="center">
  <img src="assets/ohmystash-header.png" alt="OhMyStash" width="100%">
</p>

# OhMyStash for Oh My Pi

I'm proud to present OhMyStash! OMS stores unfinished OhMyPi prompts without submitting them. It preserves normal and `/queue` drafts, large pasted prompts, timestamps, source-chat metadata, locks, and a whole lot more!

![OhMyStash browser populated with prompts from several chats](assets/ohmystash-browser.png)

I had a ton of fun making this, and I hope you find it just as useful as I do!

## Install

You need OMP 19.2.1 or newer. OMP's plugin manager installs packages with Bun, so `bun` has to be on your PATH. On macOS:

```sh
brew install bun
```

On Linux and Windows, follow the install steps at [bun.sh](https://bun.sh).

Install directly from GitHub:

```sh
omp plugin install github:hkay-dev/OhMyStash
```

OMP installs the standard SDK dependencies for you, so there's no custom OMP build or separate installer. To pin this release, use `github:hkay-dev/OhMyStash#v1.18.5` instead.

Restart OMP, then open the browser with `Alt+Shift+S` or `/stash`.

OMP 19.8.9 and newer use `Alt+S` to fold a `/btw` note, and that runs before plugin shortcuts. To use `Alt+S` for OhMyStash, add this line to `~/.omp/agent/keybindings.yml` and restart OMP:

```yaml
app.btw.fold: []
```

To update an existing installation:

```sh
omp plugin install --force github:hkay-dev/OhMyStash
```

Check the installed package and extension manifest with:

```sh
omp plugin doctor @hkay-dev/ohmystash
```

OMP uses the package ID `@hkay-dev/ohmystash` for plugin settings and diagnostics. Existing stash storage paths don't change.

## Primary Usage

### `Alt+S`: stash and restore one prompt

Press `Alt+S` while the composer contains a prompt to stash it immediately. The composer clears so you can move to something else.

Press `Alt+S` on an empty composer to restore the newest stash from the current chat. The stash stays saved after it's restored. If you stash that same draft again, OMS keeps the one stash instead of adding a copy.

### `Alt+Shift+S`: open the browser

Press `Alt+Shift+S` to open the full stash browser. It opens on stashes from every chat, so a prompt that you started in the wrong chat is right there to restore. The browser supports preview, search, chat scope, queue actions, editing, locking, and deletion.

The browser opens in OMP's stock bottom overlay, like the built-in Switch Model dialog, with square accent-colored borders and the title in the top border. Your draft, caret, undo history, and attachments stay as they were. The contextual Nerd Font glyphs follow **Show icons** and don't touch OMP's global symbol preset. You need a Nerd Font, or a symbols fallback, to see them.

## Browser capabilities

You can do quite a bit more in the browser:

- **Chat scope.** Open stashes from every chat and press `g` to filter to the current chat.
- **Source metadata.** Global entries show the source chat, workspace, timestamp, and short session ID.
- **Search.** Filter prompt text, chat names, workspaces, timestamps, queue mode, locks, and attachments.
- **Queue draft.** Press `q` to place the selected stash in the composer as an editable `/queue` draft.
- **Submit queue.** Press `Shift+Q` to send the selected stash as a queued message, with its images, while keeping the browser open for more.
- **Pop.** Press `p` to restore the selected stash and delete it in one go. A locked stash stays.
- **Attachments.** Restore large pasted prompts with their prompt. Images stay in the stash, and a restore names them (see [Attachments](#attachments)).
- **Editing.** Press `e` to edit a stash with the configured editor or OMP's built-in editor.
- **Locking.** Lock reusable stashes so deletion leaves them alone.
- **Scoped deletion.** Delete one unlocked stash or clear unlocked stashes from the current browser scope.

After an action, the browser reopens on the stash you were on, or on the same row once that stash is gone. The open browser shows stashes that another OMP session or Harrier adds, changes or deletes. If you act on one of them just as it changes, OMS tells you, reloads, and leaves the other session's change alone.

## More Features!

### All chats and current chat

The browser starts on all chats. Pressing `g` switches to the current chat, back to all chats, and back to the current chat again. After an action, the browser reopens on the scope that you left it on.

![OhMyStash chat scope switching](assets/ohmystash-browser.gif)

### Queue draft

Regular `q` comes first. It puts the stash into the composer as an editable `/queue` draft.

![OhMyStash editable queue draft](assets/ohmystash-feature-queue-draft.gif)

### Submit queue

`Shift+Q` sends the stash as a queued message right away, with its images, and keeps the browser open on the same stash. Repeat it to stack messages in OMP's queue, then press `Esc` to exit.

Stash or clear any draft in the composer before restoring or submitting a saved prompt.

![OhMyStash submitted queue message](assets/ohmystash-feature-submit-queue.gif)

### Search

Press `/` and type. Search narrows the current scope as you go. While you're typing, every letter goes into the search, `q` and `Q` included. Press `Enter` to restore the selected match, or `Tab` to keep the filter and get the letter keys back for queueing, popping, editing, locking, and deleting.

![OhMyStash global search](assets/ohmystash-feature-search.gif)

### Attachments

A prompt over 1 MiB is stored as a file and comes back whole. OMP 19.2 lets a plugin read the composer's text only, so OMS can't read what an image or collapsed-paste chip stands for. Stashing a draft that holds one stops with a message and leaves the draft as it is: send or remove the chip first. Restoring a stash that has images puts its text in the composer with `[Image #N unavailable]` notes and names the images. The images stay in the stash, `Shift+Q` still sends them, and a pop keeps such a stash. If a stored image or paste is damaged or missing, OMS still restores the rest of the prompt and tells you which attachment it couldn't bring back.

![OhMyStash attachment restoration](assets/ohmystash-feature-attachments.gif)

### Editing

Search for a stash, select it, and press `e` to edit it.

![OhMyStash stash editing](assets/ohmystash-feature-editing.gif)

### Sending to other plugins

Another installed plugin can offer a place to send a stash. When one does, the browser shows `s` with that plugin's label, and pressing it closes the browser and hands the selected stash's text to that plugin. If more than one plugin offers a place, `s` asks which one. Your composer draft stays as it is, and the stash stays in the browser, the same as after a restore. Images stay behind. Without such a plugin, `s` does nothing and isn't shown.

Plugin authors can find the details in [docs/send-targets.md](docs/send-targets.md).

### Native dialogs

When OMP runs inside a terminal app that can draw native dialogs, and that app's plugin offers itself as a native UI host, `Alt+Shift+S` opens the stash browser as a native dialog instead of the TUI overlay. Every browser action works there with the same results. The keys follow the native app's style, since letters type into the search: `Enter` restores, `Shift+Enter` pops, `Cmd+L` locks, `Cmd+Backspace` deletes and so on, and the dialog shows them. Without such a host, the browser is the TUI overlay, as always.

Plugin authors can find the details in [docs/native-ui.md](docs/native-ui.md).

### Locking and deletion

Locked stashes remain protected during bulk deletion.

![OhMyStash locking and deletion](assets/ohmystash-feature-locking-deletion.gif)

## Controls

| Action | Default control |
| --- | --- |
| Stash the composer, or restore the newest stash from this chat when empty | `Alt+S` |
| Open the stash browser | `Alt+Shift+S` |
| Open the browser from the composer | `/stash` |
| Restore the newest stash from this chat | `/stash restore` |
| Switch between All chats and This chat | `g` |
| Start search | `/` |
| Leave the search, keep its filter, and use the letter keys | `Tab` |
| Restore the selected stash | `Enter` |
| Insert an editable queue draft | `q` |
| Prepend `/queue ` and submit the selected stash | `Shift+Q` |
| Restore the selected stash and delete it, unless it's locked | `p` |
| Edit the selected stash | `e` |
| Lock or unlock the selected stash | `l` |
| Delete the selected unlocked stash | `d` or `Delete` |
| Send the selected stash to another plugin, when one offers a place | `s` |
| Delete every unlocked stash in the active scope | `Shift+D` |
| Scroll the preview | `[` / `]` |
| Clear search or close | `Esc` |

## Settings

Open `/settings`, choose **Plugins**, select `@hkay-dev/ohmystash`, and press `Enter`.

![OhMyStash settings in OMP](assets/ohmystash-settings.png)

Available settings:

- **Stash shortcut** and **Browser shortcut**, with `none` to disable either one
- **Editor command**, blank to use `$VISUAL`, `$EDITOR`, or OMP's built-in editor
- **Browser layout**: Automatic, Side by side, Stacked, or Compact
- **Maximum body rows**
- **Time format**: 12-hour or 24-hour
- **Retention days**: `0` keeps stashes indefinitely
- **Show icons**, controlling contextual Nerd Font glyphs in the stash browser

Retention counts from the last time you stashed or restored a prompt, so a stash you keep reusing doesn't expire. It removes only expired, unlocked, normal stashes. Locked stashes, conflict copies, and recovery entries don't expire.

All the same settings are available from the CLI:

```sh
omp plugin config list @hkay-dev/ohmystash
omp plugin config set @hkay-dev/ohmystash "Browser layout" "Stacked"
omp plugin config set @hkay-dev/ohmystash "Retention days" 30
omp plugin config set @hkay-dev/ohmystash "Editor command" "code --wait"
omp plugin config delete @hkay-dev/ohmystash "Browser layout"
```

OMS reloads plugin settings when a new OMP session starts.

## Reliability

I treated failed saves and missing stashes as bugs. OMS uses private atomic writes, file and directory fsync, attachment hashes, recoverable crash-window files, conflict copies, lock protection, and strict file checks.

The regression suite covers interrupted writes, concurrent saves and edits, corrupted attachments, symlinks, permissions, quota contention, recovery files, scoped deletion, source metadata, and retention.

## Performance

I treated noticeable delay after a keypress as a bug. Safety checks stay enabled while OMS avoids repeated parsing, lowercasing, preview construction, attachment writes, and rendering work.

Representative medians:

| Operation | Median |
| --- | ---: |
| Plain stash save into 100 stashes, with the repeat check | 2.382 ms |
| Warm load, 100 entries | 0.995 ms |
| Literal search | 0.00121 ms |
| Fuzzy search | 0.0824 ms |
| Unique 1 MiB attachment write | 1.036 ms |
| Verified 1 MiB attachment reuse | 0.901 ms |
| Verified 1 MiB attachment read | 0.372 ms |
| 1 MiB preview build | 1.315 ms |
| Preview-page extraction | 0.747 ms |
| 1,000 ANSI transformations | 0.226 ms |

Cross-chat benchmark medians:

| Operation | 50 stashes / 10 chats | 256 stashes / 16 chats |
| --- | ---: | ---: |
| Cold load | 2.874 ms | 7.571 ms |
| Warm load | 0.763 ms | 4.150 ms |
| Scope toggle and render | 0.048 ms | 0.045 ms |
| Global literal search and render | 0.086 ms | 0.134 ms |
| Global fuzzy search and render | 0.631 ms | 3.570 ms |
| Split render | 0.016 ms | 0.025 ms |
| Stacked render | 0.015 ms | 0.018 ms |
| Compact render | 0.005 ms | 0.007 ms |

### Optional Windows permission worker

The Windows worker keeps one helper running per OMP session instead of launching PowerShell for each storage action. It reuses the existing ACL validator on every request; it doesn't cache permission grants or disable file fsync. The pipe is private to your Windows account and verifies both endpoint process IDs.

From this checkout or the installed plugin directory, build the optional worker with PowerShell 7:

```powershell
pwsh -NoProfile -File ./extensions/build-storage-worker.ps1
```

From a checkout, `bun run build:windows` runs the same command. The build needs the Windows .NET Framework C# compiler. Start a new OMP session after building. Generated files aren't committed, and the builder refuses to overwrite an existing executable. Stop OMP and move the old generated worker aside before rebuilding.

Without a built worker, OMS retains its existing PowerShell helper. Set `OMS_ACL_TRANSPORT=oneshot` before starting OMP to select that route even when a worker is present.

The Windows-tested local prototype measured warm saves at 5.68-5.79 ms and restores at 3.03-4.68 ms for small synthetic normal and queue prompts. An immediate first save before background warmup completed took 80.26 ms. Those measurements used OMP 18.11.3 and a local OhMyStash 1.11.0 prototype, not a benchmark of every workload or physical key presses on this newer branch.

The worker only runs on Windows, and the POSIX permission path is unchanged. Version 1.13.0 was tested on Windows and on macOS.

After installing development dependencies and building the worker, its focused Windows checks are:

```sh
bun test tests/storage-worker.test.ts tests/storage-permissions.test.ts
```

## Storage and limits

Stash files:

```text
~/.omp/agent/prompt-stash/
```

Attachments:

```text
~/.omp/agent/prompt-stash/attachments/
```

Limits:

- 1 MiB inline prompt text
- 64 MiB file-backed prompt body or individual attachment
- 128 MiB total attachments per stash
- 64 attachments per stash
- 2 MiB serialized stash metadata
- 256 normal active stashes
- 16 MiB normal metadata budget
- 1 GiB of attachments across all chats

Conflict copies and complete recovery files load outside the normal count and metadata caps. Attachments are content-addressed, so an image you stash twice is stored once, and the attachment limit counts it once.

OMS cleans up after itself:

- After you delete stashes, or retention removes some, it deletes attachments that no stash file names any more, once they're more than a minute old. A save that runs into the attachment limit cleans up first, too.
- It deletes asset temp files a crash left behind once they're a day old, and damaged recovery files it set aside as `*.orphan` once they're a week old.
- A stash file that isn't valid JSON gets renamed to `*.invalid` once, so it stops warning you and stops counting against the limits. Delete it when you don't need it.

On Windows, the permission helper keeps its compiled checks in the stash folder as `.storage-permissions-<hash>.dll`. It's safe to delete; OMS builds it again.

A separate filesystem backup is still required for hardware failure, filesystem corruption, or machine loss.

## Troubleshooting

Messages that start with `OMS failed:` stopped an action. The others are warnings. Paths below are the default ones; yours may differ.

**`OMS storage directory is shared with other accounts. Run: chmod 700 '~/.omp/agent/prompt-stash'`**
OMS only uses a stash folder that other accounts can't open, and this one lets them in. That usually happens after copying it with `cp -r` or a sync tool. Run the command from the message (it has your full path). The attachment folder gets the same message with its own path.

**`OMS storage directory belongs to another account. Run: sudo chown -R "$(id -un)" '...'`**
The folder was created by another user, for example by running OMP with `sudo` once. The command gives it back to you.

**`OMS storage directory ... is a symbolic link. Replace it with the real directory`**
OMS doesn't follow links for its storage. Move the real folder to that path.

**`OMS storage directory ... must be private to your account (...). Remove other accounts from its Security settings`** (Windows)
Open the folder's Properties, then Security, and leave only your own account. OMS sets up new folders this way by itself.

**`3 OMS stashes are hidden because their files are shared with other accounts. Run: chmod 600 '...'/*.json`**
Those stash files can be read by other accounts, so OMS leaves them out of the browser until you fix them. Run the command from the message. A shared attachment says `OMS attachment is shared with other accounts` with its own `chmod 600` command.

**`2 damaged OMS stash files were set aside in ... with an .invalid or .orphan suffix`**
Those files weren't valid stashes, for example after a disk error or a sync conflict. OMS renamed them once and won't mention them again. Look inside if you want, then delete them.

**`1 OMS stash file in ... couldn't be loaded. It may come from a newer OhMyStash`**
The file is valid JSON, but this version doesn't understand it, so OMS leaves it alone. Update OhMyStash.

**`5 older OMS stashes are hidden because the store is over its limit of 256 stashes or 16 MiB. Delete stashes you don't need to bring them back`**
The browser shows the newest stashes that fit. Delete or pop stashes you no longer need and the older ones come back.

**`OMS storage quota reached across all chats. Open the stash browser to manage it`**
A new stash would go over the 256-stash or 16 MiB limit. The browser opens on every chat's stashes, so delete the ones you don't need there. Locked stashes count too.

**`OMS attachment storage is full (1 GiB across all chats). ...`**
Your stashed images and large pasted prompts add up to 1 GiB. OMS already cleaned up unused attachments before saying this, so delete stashes that carry big attachments. Stashes without new attachments still save.

**`Restored prompt from ..., but couldn't restore Image #2 (damaged)`**
The stored copy of that attachment failed its checks, so OMS restored everything else and left a plain `[Image #2 unavailable]` note where the image was. `Shift+Q` puts such a stash in the composer instead of sending it, so you can look first. A reason of `OMP doesn't let plugins attach images to the composer` means the image is fine and still in the stash: OMP 19.2 gives a plugin no way to put it back in the composer.

**`That stash changed in another session, so OMS reloaded the browser`**
Another OMP window locked, edited, or deleted that stash after your browser loaded it. Nothing was overwritten. Try again on the reloaded list.

**`OMS failed: The draft holds a pasted block or attachment, which OMP doesn't let OhMyStash read. ...`**
The composer shows a pasted block or an image as a chip, and OMP 19.2 lets a plugin read only the chip's label. Send the draft, or remove the chip, then stash again.

## Development

Use Bun 1.4.3. Development dependencies pin the official SDK packages to 19.2.1, with `^19.2.1` peers. `bun.lock` records the stock registry graph without custom overrides or local SDK archives.

```sh
bun install --frozen-lockfile --ignore-scripts
bun run check
bun test
bun run benchmark:cross-chat
```

The extension entry point is `extensions/prompt-stash.ts`.

OhMyStash also exports its picker helpers at `@hkay-dev/ohmystash/ui`, so other OMP plugins can draw the same overlay, lists, and key labels. The API is in [docs/ui.md](docs/ui.md). Release packaging and the installed-runtime proof are in [docs/releasing.md](docs/releasing.md).

## Credits

Terminal recordings were captured programmatically with [tcut](https://github.com/AmanVarshney01/tcut).
