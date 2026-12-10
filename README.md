# SUB-RECON

A small Python command-line tool for checking candidate subdomains against a base domain using DNS resolution.

It is designed as a learning project around wordlist processing, URL/hostname parsing, exception handling, and basic DNS reconnaissance.

## Features

- Reads candidate subdomain labels from a wordlist.
- Accepts a domain name or URL as the target.
- Resolves candidate hostnames with Python's `socket.gethostbyname()`.
- Performs a basic wildcard-DNS check using a random subdomain and prints a warning when a response is detected.
- Prints hostnames that resolve and their IPv4 addresses.

## Requirements

- Python 3.9 or newer
- No third-party Python packages; the tool uses the standard library.

## Usage

Run the script from the repository directory:

```bash
python Subdomain-Scanner.py --target example.com
```

Use a custom wordlist:

```bash
python Subdomain-Scanner.py --target example.com --wordlist names.txt
```

The default wordlist is `names.txt`.

## How it works

For each non-empty line in the wordlist, the tool builds a hostname in the form `candidate.example.com` and asks the system resolver to look it up. Results that resolve are printed to the terminal.

The wildcard check sends one additional DNS lookup for a randomly generated label. It is a basic warning mechanism, not a complete wildcard-detection system.

## Current limitations

- DNS lookups are synchronous.
- Resolution uses the system resolver and `gethostbyname()`, which returns IPv4 addresses.
- There is no request-rate control, structured output, or comprehensive target validation yet.
- A failed DNS lookup is treated as no result; it does not distinguish every possible DNS failure.
- Wildcard detection can produce false positives or false negatives.

## Responsible use

Use this tool only for domains you own or have explicit permission to assess. DNS enumeration can generate traffic and may be subject to an organisation's security policies and applicable law.
