# Welcome to the Pi-CLI wiki!

Pi-CLI is a command line program that be used to gather and display data from the API of a Pi-Hole.

## Live view

Pi-CLI contains a live view that can be given a variable refresh rate to periodically poll the API for up to date data. It pulls in things such as the latest queries (the number of which can be changed dynamically on the fly), the top 10 blocked/allowed domains and various bits of status data like whether the Pi-Hole is enabled or not, the number of queries it has seen and its privacy mode.

Keybinds:
* General
    * <kbd>F1</kbd> - Display all keybinds
    * <kbd>Q</kbd> - Quit live view
* Query log
    * Size
        * <kbd>E</kbd> - **Increase** query log size by `1`
        * <kbd>D</kbd> - **Decrease** query log size by `1`
        * <kbd>R</kbd> - **Increase** query log size by `10`
        * <kbd>F</kbd> - **Decrease** query log size by `10`
    * Navigation
        * <kbd>↓</kbd> - Scroll down query log list by `1` entry
        * <kbd>↑</kbd> - Scroll up query log list by `1` entry
        * <kbd>PgDn</kbd> - Scroll down query log list by `10` entries
        * <kbd>PgUp</kbd> - Scroll up query log list by `10` entries
* Pi-Hole control
    * <kbd>P</kbd> - Disable/Enable Pi-Hole (depending on its current status)

## Usage
`picli.exe [global options] command [command options] [arguments...]`

Command/subcommand hierarchy:

```
picli
│   help, h    Shows a list of commands or help for one command
│   setup, s   Configure Pi-CLI
│
└─── config, c  Interact with stored configuration settings
│   │    delete, d  Delete stored config data (config file and API key)
│   │    view, v    View config stored config data (config file and API key)
│   │    help, h    Shows a list of commands or help for one command
│   
└─── run, r     Run a one off command without booting the live view
    │    summary, s          Extract a basic summary of data from the Pi-Hole
    │    top-queries, tq     Extract the current top 10 permitted DNS queries
    │    top-ads, ta         Extract the current top 10 blocked domains
    │─── latest-queries, lq  Extract the latest queries
    │    │    --queries value, -q value  The number of queries to extract (default: 10)
    │    │    --help, -h                 show help (default: false)
    │    enable, e           Enable the Pi-Hole
    │─── disable, d          Disable the Pi-Hole
    │    │    --timeout value, -t value  A timeout in seconds. Pi-Hole will re-enable when this time has elapsed. (default: permanent)
    │    │    --help, -h                 show help (default: false)
    │    help, h             Shows a list of commands or help for one command
```


## Configuration
When running the `setup, s` command, Pi-CLI will ask for some information regarding your Pi-Hole setup so it can contact it correctly.

It needs:
1. The IP address
2. The port used to host its web interface
3. The refresh rate (in seconds) used for the live view
4. Your API key

Your API key can be found by navigating to your Pi-Hole's web interface, then clicking on 'settings'. Click on the 'API/Web interface' tab and press 'Show API token'. Copy that token and enter it into the Pi-CLI prompt. Pi-CLI will ask you where you want to store the API key. You have the option of either attempting to store securely in your system keyring, or simply adding it to the config file stored in your home directory (`~/picli-config.json`) along with all of the other config data. The latter is less secure but is a fallback option for when either Pi-CLI fails to find a keyring or it cannot be reached for some other reason.




