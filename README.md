# MPDIgnore

[![GPLv3 license](https://img.shields.io/badge/License-GPLv3-blue.svg)](http://perso.crans.org/besson/LICENSE.html)

[![GitHub](https://badgen.net/badge/icon/github?icon=github&label)](https://github.com)
[![made-with-python](https://img.shields.io/badge/Made%20with-Python-1f425f.svg)](https://www.python.org/)
[![made-with-bash](https://img.shields.io/badge/Made%20with-Bash-1f425f.svg)](https://www.gnu.org/software/bash/)
[![made-with-claude](https://img.shields.io/badge/Made%20with-Claude-1f425f.svg)](https://www.anthropic.com/claude)
[![Pull Requests welcome](https://img.shields.io/badge/PRs-welcome-ff69b4.svg?style=flat-square)](https://github.com/bonelifer/mpdignore/issues?q=is%3Aissue+is%3Aopen+label%3A%22help+wanted%22)

MPDIGNORE is a set of scripts designed to enhance the functionality of Music Player Daemon (MPD) by providing features such as ignoring specific tracks, skipping tracks, and managing playlists effectively.

Part of [MPD Music Tools](https://github.com/bonelifer/mpd-music-tools), a list of related tools for MPD, myMPD and music libraries.

## Overview

MPDIGNORE consists of two main scripts:

- **mpdignore.py**: Monitors changes to an MPD ingest playlist and adds tracks to an MPD ignore list.
- **ignore-skip.py**: Allows users to ignore or skip the current track in the MPD playlist.

## Features

- **Ignore Tracks**: Ignore specific tracks in the MPD playlist to prevent them from being played in the future.
- **Skip Tracks**: Skip the current track in the MPD playlist and proceed to the next track.
- **Playlist Management**: Automatically manage playlists by adding ignored tracks to a designated ignore list.


| File                       | Description                                                                                     |
|----------------------------|-------------------------------------------------------------------------------------------------|
| ignore-skip.py | Allows users to ignore or skip the current track in the MPD playlist (via python-mpd2). |
| ignore.sh | Bash script to call the Python script with the 'ignore' argument.                               |
| ignore | Symlink to run ignore-skip.py with the ignore arguement.                         |
| mpdignore.py | Monitors changes to an MPD ingest playlist and adds tracks to an MPD ignore list.   |
| install.sh | Bash script to install and configure the MPDIgnore system.                                        |
| config.ini.example | Template configuration file containing playlist names; installed as `~/.config/mpdignore/config.ini`. |
| skip.sh | Bash script to call the Python script with the 'skip' argument.                                    |
| skip | Symlink to run ignore-skip.py with the skip arguement. 
| mpdignore.path | Systemd path unit file to monitor changes to the MPD ingest playlist.                             |
| mpdignore.service | Systemd service unit file to run the `mpdignore.py` script.                                       |

## Requirements

- Python 3
- [python-mpd2](https://pypi.org/project/python-mpd2/) (`install.sh` installs this automatically)
- An MPD server with a readable `mpd.conf` (used to discover `playlist_directory`, `music_directory`, `port`, and `password`)

## Usage

Copy `config.ini.example` to `~/.config/mpdignore/config.ini` and adjust the ingest/mpdignore playlist names if desired, or leave them default. Then run the `install.sh` script to set up the MPDIgnore system (it will create `~/.config/mpdignore/config.ini` from the template if it doesn't already exist). You can then use the provided scripts to control various aspects of your MPD server.

## MPDIGNORE Workflow
[WORKFLOW](./DOCS/WORKFLOW.md)

## Contributing

Contributions are welcome!

- **Bug reports**: [Open an issue](https://github.com/bonelifer/mpdignore/issues).
- **Everything else** (questions, feature requests, ideas, general discussion): [Use Discussions](https://github.com/bonelifer/mpdignore/discussions).
- Pull requests are welcome for bug fixes or discussed features.

## Acknowledgments

- Inspired by [mpdignore](https://github.com/iconoclasthero/mpdignore) by [iconoclasthero](https://github.com/iconoclasthero).
- Code review, bug fixes, and documentation assisted by [Claude](https://www.anthropic.com/claude).

## License

This project is licensed under the **GNU General Public License v3.0**.

See [LICENSE](./LICENSE) for more information.
