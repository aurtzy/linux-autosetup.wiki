*[Last edited for v2.0.0]*

Open a terminal in the linux-autosetup directory and run ```bash linux-autosetup.sh```. It will prompt you to run with root priviliges if it is not run as root.

## Options

```bash linux-autosetup.sh --help``` provides some useful information on what options you can run it with:
```
Usage:
    bash linux-autosetup.sh [options]
    bash linux-autosetup.sh [mode options] [mode]
    bash linux-autosetup.sh [mode options] [mode=i/b] entries ...
modes:
    -i  --install               Run this script in install mode.
    -b  --backup                Run this script in backup mode.
        --debug                 Run this script in debug mode.
                                Not intended for normal use.

mode options:
    -c  --config <file>         Use specified config file.
                                If no / is present, script assumes default config dir.

options:
    -h  --help                  Print this help.
    -v --version                Print current version.
```