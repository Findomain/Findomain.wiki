# Welcome to the Findomain wiki!

![Findomain logo](https://raw.githubusercontent.com/Edu4rdSHL/findomain/master/images/findomain.png)

Findomain is a complete and cross-platform recon tool able to perform anumeration, discover live hosts, check http status, monitor subdomains changes and more.

Findomain is written in [Rust](https://rust-lang.org), a multi-paradigm system programming language focused on safety, especially safe concurrency.

## Key Features

* Subdomains monitoring: send alerts to Discord, Slack or Telegram webhooks.
* Parallel API querying, it makes that the maximun time that Findomain will take to search subdomains for any target is really small.
* Parallel support for subdomains resolution, in good network conditions the tool is able to resolve about 3.5k of subdomains per minute.
* DNS over TLS support.
* Specific IPv4 or IPv6 query support.
* The tool can be used as resolver only, making this a swiss knife tool.
* Read target from user argument, file or stdin, allowing it to fit into any workflow.
* Ability to write all the subdomains for multiple or single targets to an unique output file.
* Ability to write results to automatically named output files.
* Hability to query directly the Findomain database via the command line.
* Hability to import and work with data discovered by other tools.
* Quiet mode to run it silently, usefull for piping data.
* Cross platform support.
* Multiple API support.
