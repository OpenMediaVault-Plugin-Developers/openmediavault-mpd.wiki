# Welcome to the openmediavault-mpd wiki!

##  Roadmap

Some thoughts about what's missing, and what to add next:
* A web-based client, probably ympd, that could run in another tab on the plugin settings page.
ympd is not in the base Debian repository, consider using this to package and provide via omv-extras: http://git.kaliko.me/?p=ympd-debian.git;a=summary (also consider this fork of ympd: https://github.com/SuperBFG7/ympd)
* Audio output configuration could be more sophisticated - plugin-specific options (that hide and reveal depending on selected plugin?), avoid mis-configurations such as choosing mixer for replay_gain_handler when mixer_type is null or none.
* Locales/translations for languages other than English (TODO via Transifex)

### Links

#### Development thread on OMV forums
http://forums.openmediavault.org/index.php/Thread/11672-openmediavault-mpd/

#### 'User' thread on OMV forums
http://forums.openmediavault.org/index.php/Thread/11485-MPD-Music-Player-Daemon-plugin/
