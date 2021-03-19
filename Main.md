# Welcome to the Findomain wiki!

Findomain is a complete and cross-platform recon tool able to perform anumeration, discover live hosts, check http status, monitor subdomains changes and more.

Findomain is written in [Rust](https://rust-lang.org), a multi-paradigm system programming language focused on safety, especially safe concurrency.

## Key Features

* Subdomains monitoring: send alerts to Discord, Slack or Telegram webhooks when new subdomains are found.
* Ability to import and work with data discovered by other tools.
* Read target from user argument, file or stdin, allowing it to fit into any workflow.
* Built-in port scanner.
* Ability to take full screenshots of websites.
* Custom user agents support for HTTP requests.
* Separate database data per jobnames, useful to separate targets by program, platform and so on.
* Wildcards detection and management.
* Ability to apply specific filters to results such as only output subdomains containing specific strings or excluding specific ones.
* Parallel API querying, it makes that the maximun time that Findomain will take to search subdomains for any target is really small.
* Parallel support for subdomains resolution, in good network conditions the tool is able to resolve about 3.5k of subdomains per minute.
* Cross platform support, works in almost any OS including Android with Termux.
* Quiet mode to run it silently, usefull for piping data.
* The tool can be used as resolver only, making this a swiss knife tool.
* 5 different configuration file formats: JSON, INI, TOML, YAML, HJSON.
* DNS over TLS support.
* Specific IPv4 or IPv6 query support.
* Ability to write all the subdomains for multiple or single targets to an unique output file.
* Ability to write results to automatically named output files.
* Hability to query directly the Findomain database via the command line, you don't need to deal with database queries.
* Multiple API support.
