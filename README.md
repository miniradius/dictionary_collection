# dictionary_collection

## About

- The FreeRADIUS dictionary collection matches [release 3.2.11](https://github.com/FreeRADIUS/freeradius-server/releases/tag/release_3_2_11) (2026-11-26). Unchanged files may still show an older commit. See individual dictionary headers for license notices.
- GNU Radius dictionary extracted from release 1.7 (2025-12-11), GNU GPL 3.0, https://www.gnu.org/software/radius/. Unchanged files may still show an older commit.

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
