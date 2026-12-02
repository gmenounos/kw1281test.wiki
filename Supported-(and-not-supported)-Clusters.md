For support check VIN 7th, 8th digit. Example: wauzzz4B then it's: Audi A6 4B

| Make/Model | Part Num    | Cluster     | Notes |
| ---------- | ----------- | ----------- | ----- |
| &#xfeff;   |
| Audi TT 8N | 8N0 920 xxx | Marelli M73 |
| Audi TT 8N | 8N1 919 xxx | Marelli M73 |
| Audi TT 8N | 8N1 920 xxx | Marelli M73 |
| Audi TT 8N | 8N2 920 xxx | Marelli M73
| Audi A2 8Z | 8Z0 920 xxx | VDO |
| Audi A3 8L | 8L0 919 xxx | VDO |
| Audi A3 8L | 8L0 920 xxx | VDO |
| Audi A3 8L | 8L0 920 xxx | Marelli M73 |
| Audi A4 8D | 8D0 919 xxx | VDO |
| Audi A4 8D | 8D0 920 xxx | VDO |
| Audi A4 8D | 8D0 920 xxx | Marelli M73 |
| Audi A4 8E | 8E0 920 xxx | Bosch RB4 |
| Audi A4 8E | 8E0 920 xxx | Bosch RB8 |
| Audi A6 4B | 4B0 919 xxx | VDO |
| Audi A6 4B | 4B0 920 xxx | VDO |
| Audi A6 4B | 4B0 920 xxx | Marelli M73 |		
| Audi A8 4D | 4D0 919 xxx | VDO |
| Audi A8 4D | 4D0 920 xxx | VDO |
| &#xfeff;   |
| Skoda Superb 3U | 3U0 920 xxx | VDO |
| Skoda Octavia 1U | 1U1 919 xxx | VDO |
| Skoda Octavia 1U | 1U0 920 xxx | VDO |
| Skoda Fabia 6Y | 6Y1 919 xxx | VDO |
| Skoda Fabia 6Y | 6Y1 920 xxx | VDO |
| Skoda Fabia 6Y | 6Y0 920 xxx | VDO |
| Skoda Roomster 5J | 5J0 920 xxx | VDO |
| &#xfeff;   |
| Seat Alhambra 7M | 7M7 920 xxx | VDO |
| Seat Cordoba 6K | 6K0 919 xxx | VDO |
| Seat Cordoba 6K | 6K0 920 xxx | VDO |
| Seat Ibiza 6L | 6L0 920 xxx | VDO |
| Seat Ibiza 6L | 6L0 920 xxx | Marelli AGD | Supported in v1.0.11+ via a CAN bus adapter (e.g. CANable)
| Seat Leon 1M | 1M0 920 xxx | VDO |	
| Seat Toledo 1M | 1M0 920 xxx | VDO |
| Seat Toledo 1M | 1M1 920 xxx | VDO |
| &#xfeff;   |
| VW Beetle 1C | 1C0 919 xxx | Marelli M73 |
| VW Beetle 1C | 1C0 920 xxx | Marelli M73 |
| VW Beetle 1C | 1C0 920 801J | M73 V04 | Not supported
| VW Beetle 1C | 1C0 920 803E | M73 V01 | Supported via DumpS12H256Eeprom command
| VW Fox 5Z  | 5Z0 920 xxx | Marelli | [Not supported](https://github.com/gmenounos/kw1281test/issues/101)
| VW Golf 1J | 1J0 919 xxx | VDO  |			
| VW Golf 1J | 1J0 920 xxx | VDO  |
| VW Golf 1J | 1J0 920 xxx | Motometer BOO |
| VW Golf 1J | 1J0 920 xxx | Bosch Motometer RB4 |
| VW Golf 1J | 1J5 920 xxx | VDO  |
| VW Passat 3B | 3B0 919 xxx | VDO  |
| VW Passat 3B | 3B0 920 xxx | VDO  |
| VW Polo 6N | 6N0 920 xxx | VDO  | Supported unless car has a [6X0953257](#6X0953257) immobilizer box
| VW Polo 9N | 6Q0 920 xxx | VDO |
| VW Polo 9N | 6Q0 920 xxx | Marelli AGD | Supported in v1.0.11+ via a CAN bus adapter (e.g. CANable)
| VW Polo 9N | 6QS 920 xxx | VDO |
| VW Lupo 6E | 6E0 920 xxx | Bosch Motometer M00 |
| VW T4 7D | 7D0 919 xxx | VDO | [VW T4 7D](#VW-T4-7D) |
| VW T4 7D | 7D0 920 xxx | VDO | [VW T4 7D](#VW-T4-7D) |
| VW T5 7H | 7H0 920 xxx | VDO |
| VW T5 7H | 7H5 920 xxx | VDO |
| VW Sharan 7M | 7M0 920 xxx | VDO |
| VW Sharan 7M | 7M3 920 xxx | VDO |
| VW Sharan 7M | 7M5 920 xxx | VDO |
| &#xfeff;   |
| Ford Galaxy 7M | 7M0 920 xxx | VDO |

### VW T4 7D
Dashboard with green backlight no diag function, only dashboard with blue backlight supported.
### 6X0953257
The SKC would have to be retrieved from the immobilizer box with an EEPROM reader (addresses 0x66-0x67).