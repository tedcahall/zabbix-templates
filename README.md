# Zabbix templates

Zabbix templates for network gear and storage that we developed and run in our lab.

They use SNMP only. There are no scripts and nothing to install on the Zabbix server.

## Templates

| File | Device | Tested on |
|---|---|---|
| [template_ubiquiti_udm_pro_max_snmp.yaml](template_ubiquiti_udm_pro_max_snmp.yaml) | Ubiquiti UniFi Dream Machine Pro Max | UniFi OS 6.0.19 |
| [template_ubiquiti_usw_snmp.yaml](template_ubiquiti_usw_snmp.yaml) | Ubiquiti UniFi switches (USW) | USW Pro HD 24 and USW Pro XG 8 PoE, firmware 7.6.11 |
| [template_mikrotik_crs804_snmp.yaml](template_mikrotik_crs804_snmp.yaml) | MikroTik CRS804-4DDQ | RouterOS 7.25.3 |
| [template_synology_dsm_snmp.yaml](template_synology_dsm_snmp.yaml) | Synology NAS units (DSM) | DS1515 (DSM 7.1), DS1517+ (DSM 7.1 and 7.2), DS1522+ (DSM 7.4) |

All four were built and tested on Zabbix 8.0. The files are in the 8.0 format, so older Zabbix versions will not import them.

## What they collect

**UDM Pro Max:** CPU by type of work, memory, load, temperatures, fans, voltages, storage activity, traffic and errors on every port, and IP, TCP, UDP and ICMP activity.

**USW switches:** CPU by type of work, memory, load, learned addresses, and traffic, errors, drops, status and speed on every port. Ports use the names you set in UniFi.

**MikroTik CRS804:** temperatures, fans, power supplies, voltages, CPU, memory, storage, learned addresses, and traffic, errors, drops, pause signals and lost links on every connected port.

**Synology NAS:** system, fan and power status, DSM version and updates, CPU, memory, volume space and activity, every drive (health, temperature, activity and a full SMART table), network ports, connected users, NFS and, when one is connected by USB, the UPS.

## How to use them

1. Turn on SNMP on the device. We use SNMP v3.
2. In Zabbix, go to **Data collection > Templates > Import** and choose the file.
3. Add an SNMP interface to the device's host in Zabbix, with the same SNMP login.
4. Link the template to the host. Data is collected once a minute.

**Alerts are turned off when you import.** Check the limits in the template's macros, then turn on the ones you want.

## Known limits

- **USW:** the switches we tested do not share temperature, fan, PoE or SFP module readings over SNMP.
- **UDM and USW:** set the CPU core macro (`{$UDM.CPU.CORES}` or `{$USW.CPU.CORES}`) to match your device. The defaults are 4 and 1.
- **CRS804:** link speed of the 200G and 400G ports, error correction (FEC) counters and drops per queue are not available over SNMP on this switch.
- **CRS804:** the optical module readings follow MikroTik's documentation, but we have only tested with copper cables.
- **Synology:** set `{$SYNO.CPU.CORES}` to the number of CPU threads in your NAS. The default is 4.
- Other models may work, but we have not tested them.

## License

[MIT](LICENSE). Not affiliated with Zabbix, Ubiquiti or MikroTik.
