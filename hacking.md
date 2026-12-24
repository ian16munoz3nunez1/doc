
- `hydra -L <usersdb_file> -p <PASSWORD> <ip_addr> ssh` para usar `hydra` para ataques de fuerza bruta a traves de `ssh`
- `nmap -p 22 --script ssh-brute --script-args userdb=users.txt,passdb=pass.txt <ip_addr>` para usar `nmap` para ataques de fuerza bruta por `ssh`


# `tshark`

- `tshark -i eth0 -f 'src host '`
- `tshark -r <filename>.pcap -Y 'http.request.method == "POST"'` para listar todos los paquetes con metodo `http` `POST` de un archivo .pcap
- `tshark -r <filename>.pcap -Y 'http.user_agent and ip.src == 198.51.100.23' -T fields -e http.user_agent` para filtrar el `user_agent` de los paquetes de un archivo .pcap
- `tshark -r <filename>.pcap -Y 'http.request.method == "GET" and ip.src == X.X.X.X'` para filtrar las solicitudes `GET` con la ip de salida `X.X.X.X` de un archivo .pcap
- `tshark -r <filename>.pcap -Y 'frame.number == 128'` para filtrar el paquete con el numero deseado en un archivo .pcap
- `tshark -r <filename>.pcap -Y 'ip.addr == 198.51.100.23 and ip.addr == 10.10.2.15 and http.request.method == "POST"' -V` para filtrar por las direcciones IP encontradas en los paquetes con un metodo `POST` y se usa `-V` para mostrar el contenido del paquete
- `tshark -r <filename>.pcap -Y 'ip.addr == 10.10.2.15 and ip.addr == 198.51.100.23 and frame.number >= 135 and frame contains "cat"'` para buscar una cadena en el contenido del paquete deseado
- `tshark -r <filename>.pcap -Y 'ip.addr == 10.10.2.15 and ip.addr == 198.51.100.23 and frame.number == 148' -x` para mostrar el contenido en hexadecimal y ascii del paquete deseado en un archivo .pcap
- `tshark -r incidente_pinguino.pcap -Y 'ip.src == 10.10.2.15 and ip.dst == 198.51.100.23 and tcp.flags.syn == 1 and tcp.flags.ack == 0'` para filtrar las banderas de los paquetes de un archivos .pcap