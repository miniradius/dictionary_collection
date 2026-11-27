# dictionary_collection

## About

- The FreeRADIUS dictionary collection matches [release 3.2.11](https://github.com/FreeRADIUS/freeradius-server/releases/tag/release_3_2_11) (2026-11-26). See individual dictionary headers for license notices. Unchanged files may still show an older commit.
- The [GNU Radius](https://www.gnu.org/software/radius/) dictionary collection matches release 1.7 (2025-12-11). Licensed under the GNU GPL 3.0. Unchanged files may still show an older commit.

## Notes about differences between GNU Radius and FreeRADIUS 3.x dictionaries

The comparison below uses GNU Radius 1.7 and FreeRADIUS 3.2.11. When
converting configurations, check the attribute number, data type, and
vendor ID where applicable. The same attribute name can refer to a
different number.

| RADIUS attribute number | GNU Radius 1.7 | FreeRADIUS 3.2.11 |
| --- | --- | --- |
| 5 | `NAS-Port-Id` (`integer`, also known as `NAS-Port`) | `NAS-Port` (`integer`) |
| 87 | `NAS-Port-Id-String` (`string`) | `NAS-Port-Id` (`string`) |
| 50 | `Acct-Multi-Session-Id` (`integer`) | `Acct-Multi-Session-Id` (`string`) |
| 63 | `Login-LAT-Port` (`integer`) | `Login-LAT-Port` (`string`) |
| 99 | `User-UID` (`integer`) | `Framed-IPv6-Route` (`string`) |
| 100 | `User-GID` (`integer`) | `Framed-IPv6-Pool` (`string`) |

For example, GNU Radius `NAS-Port-Id` maps to FreeRADIUS `NAS-Port`.
GNU Radius `NAS-Port-Id-String` maps to FreeRADIUS `NAS-Port-Id`.
For standard attribute assignments, see the
[IANA RADIUS registry](https://www.iana.org/assignments/radius-types/).

Vendor-specific dictionaries can also differ. For Cisco (vendor ID 9),
`Cisco-IP-Pool-Definition` (attribute 217) is an `integer` in GNU Radius
and a `string` in FreeRADIUS. For Ascend (vendor ID 529), `Ascend-X25-Nui`
is attribute 45 in GNU Radius and attribute 40 in FreeRADIUS.

Some differences concern how a server represents data. For example,
GNU Radius declares `CHAP-Password` as a binary `string`, while FreeRADIUS
declares it as `octets`. Internal attributes can differ too. For example,
`Auth-Type = Local` has value 0 in GNU Radius and 1 in FreeRADIUS.

## Notes about DHCP Option82 injected by RouterOS bridge

- Configuration (RouterOS v7.9.2)
```
/ip dhcp-server set <bridge> address-pool=static-only
/ip dhcp-server config set radius-password=same-as-user|empty
/interface bridge set <bridge> dhcp-snooping=yes add-dhcp-option82=yes
```

- RouterOS sends DHCP Option82 values (Agent-Remote-Id, Agent-Circuit-Id, ADSL-Agent-Remote-Id, ADSL-Agent-Circuit-Id) as string not as octets. However, these AVPs are defined as octets in dictionaries (dictionary.rfc4679, dictionary.ericsson.ab).
- You can rewrite data type for these AVP in these dictionaries (octets > string) if you use only RouterOS NAS devices.
- Or you can use dictionaries as they are and convert the hexadecimal values to the string if you get a message with Option82 from RouterOS.
- Hexadecimal octets to ASCII: `echo "hexadecimal" | xxd -r -p`
