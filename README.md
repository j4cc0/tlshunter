# tlshunter
Wrapper around nmap and testssl to scan for SSL/TLS details and store them in a sqlite3 database

> [!CAUTION]
>  Not fully tested yet. Expect bugs.

## Usage

tlshunter [-nhB] [-W 900-3600] [-T 2-30] [-m 1-100] [-d 1-3] [-o nmap-options] [-t testssl-options] <file-containing-hostnames> <file-containing-port-numbers> [output-directory]  

Scan all hosts from file-containing-hostnames on ports as specified in file-containing-port-numbers for TLS details using nmap and testssl.sh. Resulting output is stored in output-directory.  
The CSV file from testssl is used to build a sqlite3 database, containing all TLS details.  
Final result is an overview of TLS versions used per host,ip and port-number, as well as indicators for which hosts are capable of post quantum secure communication and which are not.  

-B Bypass portscan. If you have a testssl configuration prepared and ready and don't need any target ports scanned. This requires your configuration to comply to testssl's format.  
-T testssl maximum connect timeout. Default: 10  
-W testssl maximum seconds a single TLS scan may take. Default: 1800  
-m testssl maximum number of forked processes. Default: 3  
-d debugging. Use 1-3. 3 is very verbose. Default: empty.   
-o nmap options you may need. Use quotes, for example: -o '--scan-delay=1 --max-rate=10 --max-hostgroup=5'  
-t testssl options you may need. Use quotes, for example: -t '--sneaky'  

> **_NOTE:_**
> Passing invalid nmap- or testssl-options can potentially break scanning. When in doubt, use -d 1 to enable debugging.  

----

Example 1, running without any option:

```
$ ./tlshunter.sh
┌──────────────────────────────────────┐        
│░▀█▀░█░░░█▀▀░█░█░█░█░█▀█░▀█▀░█▀▀░█▀▄░░│  
│░░█░░█░░░▀▀█░█▀█░█░█░█░█░░█░░█▀▀░█▀▄░░│  
│░░▀░░▀▀▀░▀▀▀░▀░▀░▀▀▀░▀░▀░░▀░░▀▀▀░▀░▀░░│  
└──────────────────────────────────────┘  
  
[+] Thu Dec 31 12:02:41 PM CET 2026 -- tlshunter checking prerequisites.  
[!] Tmux is not detected. Continuing in 5 seconds, or hit CTRL-C now.  
[+] Output is in: tlshunter-20261231  
[+] Thu Dec 31 12:02:46 PM CET 2026 -- tlshunter has started.  
[+] Proceeding with portscanning.  
[+] Running nmap to verify open ports and host availability. This may take a while....  
[+] Constructing testssl configuration...  
[+] Running testssl on available hosts and ports. This may take a while....  
[+] Now generating tlshunter-20261231/tlshunter.db  
[+] Adding views to the database.  
[+] [ ===== Just a few demo queries to help you get started ===== ]  
[+] Total number of hosts queried:  
╭───────────────╮  
│ counted_hosts │  
╞═══════════════╡  
│             1 │  
╰───────────────╯  
[+] Total amount of ports queried:  
╭───────────────╮  
│ ports_queried │  
╞═══════════════╡  
│             1 │  
╰───────────────╯  
[+] Potential VULNERABLE HOSTS:  
╭────┬─────────┬──────┬──────────┬─────────┬─────┬─────╮  
│ id │ fqdn/ip │ port │ severity │ finding │ cve │ cwe │  
╘════╧═════════╧══════╧══════════╧═════════╧═════╧═════╛  
[+] Certificate expiry:  
╭───────┬────┬───────────────┬───────────────────┬──────────────┬────────────────────┬────────────┬──────────────┬─────────────┬─────────────────┬────────────────────╮  
│fqdn/ip│port│cert_commonName│cert_subjectAltName│cert_caIssuers│cert_signatureAlg...│cert_keySize│cert_notBefore│cert_notAfter│cert_validfordays│cert_expireswithi...│  
╘═══════╧════╧═══════════════╧═══════════════════╧══════════════╧════════════════════╧════════════╧══════════════╧═════════════╧═════════════════╧════════════════════╛  
[+] (Soon) expired certificates:  
╭───────┬────┬───────────────┬───────────────────┬──────────────┬────────────────────┬────────────┬──────────────┬─────────────┬─────────────────┬────────────────────╮  
│fqdn/ip│port│cert_commonName│cert_subjectAltName│cert_caIssuers│cert_signatureAlg...│cert_keySize│cert_notBefore│cert_notAfter│cert_validfordays│cert_expireswithi...│  
╘═══════╧════╧═══════════════╧═══════════════════╧══════════════╧════════════════════╧════════════╧══════════════╧═════════════╧═════════════════╧════════════════════╛  
[+] TLS versions found on the following hosts:  
╭────────────┬────────────────┬───────┬─────────╮  
│    host    │       ip       │ port  │ tls_ver │  
╞════════════╪════════════════╪═══════╪═════════╡  
│ badssl.com │ 104.154.89.105 │ '443' │ TLSv1.1 │  
│ badssl.com │ 104.154.89.105 │ '443' │ TLSv1.2 │  
╰────────────┴────────────────┴───────┴─────────╯  
[+] TLS versions in use:  
╭─────────────┬───────────┬────────────╮  
│ TLS version │ Occurence │ Percentage │  
╞═════════════╪═══════════╪════════════╡  
│ TLSv1.1     │         1 │       50.0 │  
│ TLSv1.2     │         1 │       50.0 │  
╰─────────────┴───────────┴────────────╯  
[+] ECDHE curves found:  
╭───────────────────────────┬───────┬────────────╮  
│          fqdn/ip          │ port  │   curve    │  
╞═══════════════════════════╪═══════╪════════════╡  
│ badssl.com/104.154.89.105 │ '443' │ prime256v1 │  
╰───────────────────────────┴───────┴────────────╯  
[+] Post Quantum Secure transport (not certificate) capable hosts:  
╭──────┬────┬──────╮  
│ host │ ip │ port │  
╘══════╧════╧══════╛  
[+] Post Quantum transport UNSAFE hosts:  
╭────────────┬────────────────┬───────╮  
│    host    │       ip       │ port  │  
╞════════════╪════════════════╪═══════╡  
│ badssl.com │ 104.154.89.105 │ '443' │  
╰────────────┴────────────────┴───────╯  
[+] (PQ) Key Encapsulation Mechanisms:  
╭─────────┬──────┬─────╮  
│ fqdn/ip │ port │ KEM │  
╘═════════╧══════╧═════╛  
[+] Hosts that have TLSv1.2, but do not have TLSv1.3:  
╭────────────┬────────────────┬───────╮  
│    host    │       ip       │ port  │  
╞════════════╪════════════════╪═══════╡  
│ badssl.com │ 104.154.89.105 │ '443' │  
╰────────────┴────────────────┴───────╯  
[+] Thu Dec 31 12:12:17 PM CET 2026 -- tlshunter done.  
  
```

> **_NOTE:_**
> Examples to follow here
