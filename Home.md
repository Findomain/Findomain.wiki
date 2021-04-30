# Welcome to the Findomain wiki!

Findomain is a complete and cross-platform recon tool able to perform enumeration, discover live hosts, check HTTP status, monitor subdomains changes, and more.

Findomain is written in [Rust](https://rust-lang.org), a multi-paradigm system programming language focused on safety, especially safe concurrency.

##  Key Features

* Subdomains monitoring: send alerts to Discord, Slack, or Telegram webhooks when new subdomains are found.
* Ability to import and work with data discovered by other tools.
* Read target from user argument, file or stdin, allowing it to fit into any workflow.
* Built-in port scanner.
* Ability to take full screenshots of websites.
* Custom user agents support for HTTP requests.
* Separate database data per jobnames, useful to separate targets by program, platform, and so on.
* Wildcards detection and management.
* Ability to apply specific filters to results such as only output subdomains containing specific strings or excluding specific ones.
* Parallel API querying, makes that the maximum time that Findomain will take to search subdomains for any target is really small.
* Parallel support for subdomains resolution, in good network conditions the tool can resolve about 3.5k of subdomains per minute.
* Cross-platform support works in almost any OS including Android with Termux.
* Quiet mode to run it silently, useful for piping data.
* The tool can be used as a resolver only, making this a swiss knife tool.
* 5 different configuration file formats: JSON, INI, TOML, YAML, HJSON.
* DNS over TLS support.
* Specific IPv4 or IPv6 query support.
* Ability to write all the subdomains for multiple or single targets to a unique output file.
* Ability to write results to automatically named output files.
* Ability to query directly the Findomain database via the command line, you don't need to deal with database queries.
* Multiple API support.