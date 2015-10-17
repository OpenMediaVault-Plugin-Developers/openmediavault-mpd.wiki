# Welcome to the openmediavault-mpd wiki!

##  Roadmap

Some thoughts about what's missing, and what to add next:
* A web-based client, probably ympd, that could run in another tab on the plugin settings page.
ympd is not in the base Debian repository, possibly use this one: https://nyxi.eu/repository/
* Audio output configuration could be more sophisticated - plugin-specific options (that hide and reveal depending on selected plugin?), avoid mis-configurations such as choosing mixer for replay_gain_handler when mixer_type is null or none.
* Locales/translations for languages other than English. This will probably be left for others to contribute...