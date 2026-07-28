<img width="1912" height="1075" alt="image" src="https://github.com/user-attachments/assets/0dbaad54-e653-4548-b069-882d781af330" /><img width="1912" height="1075" alt="image" src="https://github.com/user-attachments/assets/80674f7a-664e-4115-a236-a63ce3b8f90c" />Cooperativa de Agua - Infraestructura de Red Empresarial (Packet Tracer)
Descripción

Este proyecto corresponde a mi trabajo práctico final, desarrollado en equipo, para la materia Enterprise Networking, Security and Automation (CCNA 3).

El objetivo fue diseñar e implementar la infraestructura de red de una cooperativa de agua con múltiples sedes distribuidas geográficamente, permitiendo que cada sucursal opere de forma independiente mientras mantiene comunicación segura con la sede central.

La red fue diseñada contemplando alta disponibilidad, segmentación mediante VLANs, enrutamiento dinámico, acceso seguro a los recursos corporativos y conectividad WAN entre todas las sedes.

Topología

##La infraestructura está compuesta por:

Sede Central (Córdoba)
Centro de servidores (Buenos Aires)
Router de borde 
Varias sucursales conectadas mediante WAN
Red inalámbrica administrada mediante WLC

##Objetivos del proyecto
Diseñar una red empresarial escalable.
Implementar conectividad entre múltiples sucursales.
Segmentar la red mediante VLANs.
Centralizar servicios de infraestructura.
Proveer acceso seguro mediante VPN.
Implementar redundancia y protocolos de alta disponibilidad.
Garantizar conectividad end-to-end entre todas las sedes.
Tecnologías implementadas

##Durante el desarrollo del laboratorio se configuraron las siguientes tecnologías:

Switching
VLANs
Trunking IEEE 802.1Q
VLAN Nativa
VLAN de Management
SVI (Switch Virtual Interface)
Inter-VLAN Routing
Router on a Stick (ROAS)
EtherChannel (LACP y PAgP)
Spanning Tree
Routing
OSPF
BGP
Rutas estáticas
NAT/PAT
DHCP
Seguridad
VPN GRE sobre IPSec
AAA mediante TACACS+
Administración remota mediante SSH
Servicios
DNS
WEB
Syslog
AAA/TACACS+
VoIP
Wireless
Wireless LAN Controller (WLC)
Access Points
Redes inalámbricas para usuarios
Infraestructura WAN

Las distintas sedes se encuentran interconectadas mediante enlaces WAN simulando diferentes proveedores.

La comunicación entre la sede principal y el centro de servidores ubicado en Buenos Aires se realiza mediante una VPN GRE sobre IPSec, permitiendo el acceso seguro a los servicios corporativos.

##Servidores implementados

##En el laboratorio se configuraron los siguientes servicios:

Servicio	Función
DNS	Resolución de nombres
WEB	Publicación de sitio interno
Syslog	Centralización de logs
AAA (TACACS+)	Autenticación de dispositivos de red
DHCP	Asignación dinámica de direcciones IP

Como demostración del funcionamiento de AAA, se configuró la autenticación TACACS+ sobre el router Córdoba P2.

##Conectividad validada

##Se verificó correctamente:

Comunicación entre VLANs.
Comunicación entre todas las sucursales.
Acceso a los servidores centrales.
Resolución DNS.
Acceso al servidor WEB.
Registro de eventos mediante Syslog.
Funcionamiento de autenticación TACACS+.
Comunicación mediante VPN.
Conectividad hacia la WAN.
Conectividad end-to-end.
Herramientas utilizadas
Cisco Packet Tracer
Cisco IOS
CCNA Enterprise Networking, Security and Automation
Aprendizajes

##Este proyecto permitió integrar en un único escenario los conocimientos adquiridos durante el curso CCNA, incluyendo:

Diseño de redes empresariales.
Segmentación de redes.
Routing dinámico.
Seguridad en redes.
Redes inalámbricas.
Servicios de infraestructura.
Administración de dispositivos Cisco.
Resolución de problemas de conectividad.

[Stefania Eliana Randazzo] - [Configuración Router de borde, Córdoba P1-P2 (con sus LANs respectivas) y Central BsAs (con sus servidores) y BGP]

[Lenadro Gomez] - [Configuración sucursal Ansenusa y Bell Ville]

[Carlos Gimenez] - [Planta de tratamiento de afluentes Villa María, Sucursal Río Cuarto]

[David Pacheco] - [Sucursal Capital]
