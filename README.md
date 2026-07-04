# VPN Site-to-Site IKEv2 basada en Políticas (Crypto Map)

Video de referencia: https://youtu.be/bCfEJUN1fdc

## Descripción

Misma topología que el escenario IKEv1 basado en políticas, pero migrada a **IKEv2**, usando `crypto ikev2 proposal`, `crypto ikev2 policy`, `crypto ikev2 keyring` y `crypto ikev2 profile` en lugar de `crypto isakmp`. El tráfico sigue siendo policy-based (ACL + crypto map).

## Topología

```
LAN A (10.6.82.0/25) -- Peer A -- ISP -- Peer B -- LAN B (10.6.82.128/25)
```

## Direccionamiento IP

| Dispositivo | Interfaz | IP / Máscara            |
|-------------|----------|--------------------------|
| ISP         | e0/0     | 20.6.82.1 /30            |
| ISP         | e0/1     | 20.6.82.5 /30            |
| Peer A      | e0/0     | 20.6.82.2 /30            |
| Peer A      | e0/1     | 10.6.82.1 /25 (LAN A)    |
| Peer B      | e0/0     | 20.6.82.6 /30            |
| Peer B      | e0/1     | 10.6.82.129 /25 (LAN B)  |
| PC1 (VPCS)  | -        | 10.6.82.10/25, gw 10.6.82.1   |
| PC2 (VPCS)  | -        | 10.6.82.138/25, gw 10.6.82.129 |

## Parámetros IKEv2 / IPsec

| Parámetro   | Valor                              |
|-------------|-------------------------------------|
| encryption  | aes-cbc-256                        |
| integrity   | sha256                             |
| group (DH)  | 14                                  |
| keyring PSK | CLAVE0682                          |
| transform-set | esp-aes 256 esp-sha256-hmac, modo tunnel |

## Configuración

### ISP

```
interface e0/0
 ip address 20.6.82.1 255.255.255.252
 no shut
interface e0/1
 ip address 20.6.82.5 255.255.255.252
 no shut
```

### Peer A

```
interface e0/0
 ip address 20.6.82.2 255.255.255.252
 no shutdown
interface e0/1
 ip address 10.6.82.1 255.255.255.128
 no shutdown
ip route 0.0.0.0 0.0.0.0 20.6.82.1

! ACL de tráfico interesante
ip access-list extended VPN-ACL
 permit ip 10.6.82.0 0.0.0.127 10.6.82.128 0.0.0.127

! IKEv2
crypto ikev2 proposal PROP0682
 encryption aes-cbc-256
 integrity sha256
 group 14

crypto ikev2 policy POL0682
 proposal PROP0682

crypto ikev2 keyring KEY0682
 peer R2
  address 20.6.82.6
  pre-shared-key CLAVE0682

crypto ikev2 profile PROF0682
 match identity remote address 20.6.82.6 255.255.255.255
 authentication local pre-share
 authentication remote pre-share
 keyring local KEY0682

! IPsec
crypto ipsec transform-set TS0682 esp-aes 256 esp-sha256-hmac
 mode tunnel

crypto map MAP0682 10 ipsec-isakmp
 set peer 20.6.82.6
 set transform-set TS0682
 set ikev2-profile PROF0682
 match address VPN-ACL

interface e0/0
 crypto map MAP0682
```

### Peer B

```
interface e0/0
 ip address 20.6.82.6 255.255.255.252
 no shutdown
interface e0/1
 ip address 10.6.82.129 255.255.255.128
 no shutdown
ip route 0.0.0.0 0.0.0.0 20.6.82.5

! ACL invertida
ip access-list extended VPN-ACL
 permit ip 10.6.82.128 0.0.0.127 10.6.82.0 0.0.0.127

! IKEv2
crypto ikev2 proposal PROP0682
 encryption aes-cbc-256
 integrity sha256
 group 14

crypto ikev2 policy POL0682
 proposal PROP0682

crypto ikev2 keyring KEY0682
 peer R1
  address 20.6.82.2
  pre-shared-key CLAVE0682

crypto ikev2 profile PROF0682
 match identity remote address 20.6.82.2 255.255.255.255
 authentication local pre-share
 authentication remote pre-share
 keyring local KEY0682

! IPsec
crypto ipsec transform-set TS0682 esp-aes 256 esp-sha256-hmac
 mode tunnel

crypto map MAP0682 10 ipsec-isakmp
 set peer 20.6.82.2
 set transform-set TS0682
 set ikev2-profile PROF0682
 match address VPN-ACL

interface e0/0
 crypto map MAP0682
```

### Hosts finales (VPCS)

```
PC1: ip 10.6.82.10/25 10.6.82.1
PC2: ip 10.6.82.138/25 10.6.82.129
```

## Verificación

```
show crypto ikev2 sa
show crypto ipsec sa
show crypto map
ping 10.6.82.138 source 10.6.82.10
```
