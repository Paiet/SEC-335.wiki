- SYN scan (`-sS`) vs. full connect scan (`-sT`)

-   Look at the man page for nmap
-   Wireshark capture both `-sS` and `-sT` scans to see the differences

- Port selection (`-p`)

-   Simple port selections
    -   Single Port
    -   Port range (`1-1024, -1024, 50000-`)
        -   All ports (`-p-`)
    -   Specific ports (eg `21,23,80,443`,etc)
-   TCP and/or UDP port scanning
    -   `-sU` scans UDP ports
        -   Then you specify the port number like normal
    -   You can scan for both TCP and UDP ports at the same time
        -   `nmap -sU -sS -p U:53,64,T:21,23,80 10.0.0.165`

- Service identification (-sV)

-   `--version-intensity`
    -   Scale of 0 - 9
        -   `--version-light` == `--version-intensity 2`

- OS fingerprinting (-O)

- Disabling ping (-Pn)

-   Skip host discovery
    -   Will attempt to scan host without pinging to determine if up first
-   `--send-ip` and `--disable-arp-ping`
    -   Used in local network environments

- Target input file (-iL)

- Timing (-T)

-   6 timing options
    -   0 : Paranoid
    -   1 : Sneaky
    -   2 : Polite
    -   3 : Normal
    -   4 : Aggressive
    -   5 : Insane

- Output parameters

-   -oA (Dump ALL formats)
-   -oN (Dump to .nmap file)
-   -oG (Dump to grepable file)
-   -oX (Dump to XML file)
    -   Use `xsltproc` to render XML in HTML document
        -   `xsltproc nmap_output.xml -o nmap_output.html`