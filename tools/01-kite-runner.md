## 1. General & Help Commands

- `kr --help` — View global help, available subcommands, and flags.
- `kr scan --help` — View help and syntax specific to structured `.kite` route scanning.
- `kr brute --help` — View help and syntax specific to standard text-based brute-forcing.
- `kr wordlist list` — List all available built-in Assetnote wordlists ready to use. [1, 2]
### proxy kiterunner to caido 

```bash
kr kb replay -w ~/api/wordlists/data/routes-large.kite --proxy=http://http://localhost:8090/
```

---

## 2. Structured API Scanning (`kr scan`)

- Scan a single target with a `.kite` wordlist:
    
    ```bash
    kr scan https://example.com -w routes.kite
    ```

- Use a built-in Assetnote wordlist (limiting to the first N lines):
    
    ```bash
    kr scan https://example.com -A=apiroutes-210228:20000
    ```
    
    _(The syntax restricts the scan to the top entries)._
- Scan a list of hosts from a file:
    
    ```bash
    kr scan hosts.txt -w routes.kite -x 5 -j 100
    ```
    
- Filter out unwanted HTTP status codes:
    
    ```bash
    kr scan https://example.com -w routes.kite --fail-status-codes 400,401,403,404,501,502
    ```
    
- Ignore specific response content lengths (e.g., standard 34-byte error pages): [3]
    
    ```bash
    kr scan https://example.com -w routes.kite --ignore-length=34
    ```
    

---

## 3. Traditional Brute-Forcing (`kr brute`)

- Run a standard wordlist brute-force attack:
    
    ```bash
    kr brute https://target.com/subapp/ -w paths.txt
    ```
    
- Brute-force with specific file extensions and Dirsearch compatibility (`-D`):
    
    ```bash
    kr brute https://target.com/subapp/ -w dirsearch.txt -e json,txt -D
    ```
    
    _(The `-D` flag replaces `%EXT%` placeholders in dirsearch-style wordlists)._ [3, 4]

---

## 4. Key Performance & Concurrency Flags

- — Maximum number of concurrent connections per single host (default is `3`; recommended safe range is `5`–`10` to avoid rate-limiting or DoS).
- — Maximum number of parallel hosts to scan simultaneously (default is `50`).
- — Set logging verbosity (`error`, `info`, `debug`, `trace`).
- — Set output format (`pretty`, `json`, `text`). [2, 3]

---

## 5. Wordlist Conversion (`kr kb`)

- Convert a `.txt` wordlist into a `.kite` format:
    
    ```bash
    kr kb convert wordlist.txt wordlist.kite
    ```
    
- Convert a `.kite` file back into plain text:
    
    ```bash
    kr kb convert wordlist.kite wordlist.txt
    ```
    

---
