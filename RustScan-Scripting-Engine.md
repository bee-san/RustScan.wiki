RustScan can run your own scripts, in any language, on the hosts and ports it finds.

**The full guide is in the repository: [docs/scripting.md](https://github.com/bee-san/RustScan/blob/master/docs/scripting.md).** It covers the script header, all placeholders, time limits, JSON output, Windows, and examples in Python, Shell and Perl.

This page is a summary. Some of it needs a version newer than 2.4.1.

# Choosing what runs

```
rustscan -a 127.0.0.1                    # Nmap, the default
rustscan -a 127.0.0.1 --scripts none     # Nothing, only list the open ports
rustscan -a 127.0.0.1 --scripts custom   # Your own scripts
rustscan --scripts list                  # Show what custom would run, and why
```

# A custom script

1. Create `.rustscan_scripts.toml` in your home folder. It selects scripts by tag:

```toml
tags = ["example"]
```

2. Create the folder `.rustscan_scripts` in your home folder, and put this in it as `example.py`:

```python
#!/usr/bin/env python3
#tags = ["example"]
#port = "80,443"
#call_format = "python3 {{script}} {{ip}} {{port}}"

import sys

print("Python script ran with arguments", sys.argv)
```

3. Run `rustscan -a 127.0.0.1 --scripts custom`.

The comments at the top are the header:

* `tags`: the script runs if it has all the tags in `.rustscan_scripts.toml`.
* `port`: it only runs if one of these ports is open. Leave it out to run on any open port.
* `call_format`: the command to run. RustScan fills in the parts in `{{ }}`.

# Contributing scripts

If you make a script that others can use, please open a pull request that adds it to [examples/scripts](https://github.com/bee-san/RustScan/tree/master/examples/scripts).
