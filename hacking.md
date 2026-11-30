
- `hydra -L <usersdb_file> -p <PASSWORD> <ip_addr> ssh` para usar `hydra` para ataques de fuerza bruta a traves de `ssh`
- `nmap -p 22 --script ssh-brute --script-args userdb=users.txt,passdb=pass.txt <ip_addr>` para usar `nmap` para ataques de fuerza bruta por `ssh`