### Reference

Format of RFID data sent from the Arduino:

`XXXXXXXXXXXX:P1` - Tag from Socket 1

`XXXXXXXXXXXX:P2` - Tag from Socket 2

`XXXXXXXXXXXX:P3` - Tag from Socket 3

Commands from the App to Arduino:

`Q` to turn ON Socket 1
`W` to turn OFF Socket 1

`E` to turn ON Socket 2
`R` to turn OFF Socket 2

`T` to turn ON Socket 3
`Y` to turn OFF Socket 3

`A` to turn ON light
`S` to turn OFF light

`D` to turn ON fan
`F` to turn OFF fan

### Tariff

| *Start Time* | *End Time* | *Tariff* |
|--------------|------------|----------|
| 0700         | 1100       | 7.0      |
| 1100         | 1800       | 6.3      |
| 1800         | 2300       | 7.0      |
| 2300         | 0700       | 4.5      |
_*Tariff in Rs/kWh_
