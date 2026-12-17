### tabla filter - políticas por defecto y cadenas
* `:INPUT ACCEPT [0:0]`: política por defecto de entrada en aceptar, sin paquetes ni bytes contabilizados al guardar.
* `:FORWARD ACCEPT [0:0]`: política por defecto de reenvío en aceptar.
* `:OUTPUT ACCEPT [0:0]`: política por defecto de salida en aceptar.
* `:SSH - [0:0]`: creación de una cadena personalizada de usuario llamada `SSH` sin política por defecto.

### cadena input
* `-A INPUT -m conntrack --ctstate RELATED,ESTABLISHED -j ACCEPT`: acepta cualquier paquete entrante cuya conexión ya esté establecida o esté relacionada con una existente.
* `-A INPUT -i lo -m conntrack --ctstate NEW -j ACCEPT`: acepta nuevas conexiones entrantes que entren exclusivamente por la interfaz de loopback (`lo`).
* `-A INPUT -p tcp -m tcp --dport 22 -m conntrack --ctstate NEW -j SSH`: redirige a la cadena personalizada `SSH` los paquetes tcp nuevos destinados al puerto 22.
* `-A INPUT -p tcp -m multiport --dports 80,443 -m iprange --src-range 192.168.4.1-192.168.4.40 -m conntrack --ctstate NEW -j ACCEPT`: acepta nuevas conexiones tcp dirigidas a los puertos 80 (http) y 443 (https) solo cuando la ip de origen está entre `192.168.4.1` y `192.168.4.40` inclusive.
* `-A INPUT -p tcp -m multiport --dports 25,143 -m iprange --src-range 192.168.4.1-192.168.4.10 -m conntrack --ctstate NEW -j ACCEPT`: acepta nuevas conexiones tcp dirigidas a los puertos 25 (smtp) y 143 (imap) solo cuando la ip de origen está entre `192.168.4.1` y `192.168.4.10` inclusive.
* `-A INPUT -d 255.255.255.255/32 -j DROP`: descarta sin responder cualquier paquete con ip de destino `255.255.255.255` (broadcast limitado).
* `-A INPUT -d 192.168.4.255/32 -j DROP`: descarta sin responder cualquier paquete con ip de destino `192.168.4.255` (broadcast dirigido de la subred `192.168.4.0/24`).
* `-A INPUT -d 224.0.0.0/4 -j DROP`: descarta sin responder cualquier paquete con ip de destino en el rango multicast `224.0.0.0` a `239.255.255.255`.
* `-A INPUT -j NFLOG --nflog-prefix "brais: CleanUp INPUT "`: envía al registro netlink (`nflog`) cualquier paquete entrante que no haya coincidido con las reglas anteriores, añadiendo el prefijo `"brais: CleanUp INPUT "`.
* `-A INPUT -j REJECT --reject-with icmp-port-unreachable`: rechaza esos paquetes entrantes no coincidentes devolviendo un mensaje icmp de tipo `port-unreachable`.

### cadena forward
* `-A FORWARD -j NFLOG --nflog-prefix "brais: CleanUp FORWARD "`: envía al registro netlink (`nflog`) cualquier paquete que intente atravesar el servidor para ser reenviado, añadiendo el prefijo `"brais: CleanUp FORWARD "`.
* `-A FORWARD -j REJECT --reject-with icmp-port-unreachable`: rechaza esos paquetes reenviados devolviendo un mensaje icmp de tipo `port-unreachable`.

### cadena output
* `-A OUTPUT -m conntrack --ctstate RELATED,ESTABLISHED -j ACCEPT`: acepta cualquier paquete saliente cuya conexión ya esté establecida o esté relacionada con una existente.
* `-A OUTPUT -o lo -m conntrack --ctstate NEW -j ACCEPT`: acepta nuevas conexiones salientes que salgan exclusivamente por la interfaz de loopback (`lo`).
* `-A OUTPUT -d 8.8.8.8/32 -p udp -m udp --dport 53 -m conntrack --ctstate NEW -j ACCEPT`: acepta nuevas conexiones salientes por protocolo udp hacia el puerto 53 (dns) exclusivamente cuando la ip de destino es `8.8.8.8`.
* `-A OUTPUT -p tcp -m tcp --dport 80 -m conntrack --ctstate NEW -j ACCEPT`: acepta nuevas conexiones salientes por protocolo tcp hacia el puerto 80 (http) hacia cualquier ip de destino.
* `-A OUTPUT -j NFLOG --nflog-prefix "brais: CleanUp OUTPUT "`: envía al registro netlink (`nflog`) cualquier paquete saliente que no haya coincidido con las reglas anteriores, añadiendo el prefijo `"brais: CleanUp OUTPUT "`.
* `-A OUTPUT -j REJECT --reject-with icmp-port-unreachable`: rechaza esos paquetes salientes no coincidentes devolviendo un mensaje icmp de tipo `port-unreachable`.

### cadena ssh
* `-A SSH -m iprange --src-range 192.168.4.1-192.168.4.10 -j ACCEPT`: acepta el paquete (que viene derivado del puerto 22 tcp en `input`) solo cuando la ip de origen está entre `192.168.4.1` y `192.168.4.10` inclusive.
* `-A SSH -j NFLOG --nflog-prefix "brais: ssh "`: envía al registro netlink (`nflog`) cualquier intento de conexión ssh cuya ip de origen esté fuera del rango `192.168.4.1`-`192.168.4.10`, añadiendo el prefijo `"brais: ssh "`.
* `-A SSH -j DROP`: descarta sin enviar ninguna respuesta esos intentos de conexión ssh no autorizados.

### tabla nat
* `:PREROUTING ACCEPT [0:0]`: política por defecto de prerouting en aceptar, sin reglas de traducción de direcciones.
* `:INPUT ACCEPT [0:0]`: política por defecto de input en aceptar, sin reglas de nat.
* `:OUTPUT ACCEPT [0:0]`: política por defecto de output en aceptar, sin reglas de nat.
* `:POSTROUTING ACCEPT [0:0]`: política por defecto de postrouting en aceptar, sin reglas de enmascaramiento ni snat.
