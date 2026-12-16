# 1.0.11

- Nová verze dat kvůli Noozy na PC 1.0.85 a v telefonu 0.923. Aktualizuj všechno společně, jinak se spojení pozastaví, dokud nemají stejnou verzi.

# 1.0.10

- Když má Noozy na PC nebo v telefonu jinou verzi než Watcher, stránka Watcheru napíše, co je potřeba aktualizovat.
  Data jsou v pořádku, po aktualizaci se spojení obnoví samo.
- Drobné opravy chyb.

# 1.0.9

- Drobné opravy chyb.

# 1.0.8

- Patří k Noozy s databází 38 (kalibrace filamentu podle tiskárny a trysky). Aktualizuj spolu s Noozy na PC
  a v telefonu, jinak se spolu nespojí.

# 1.0.7

- Patří k Noozy s databází 37 (střed náplně u refillu). Aktualizuj spolu s Noozy na PC a v telefonu, jinak se
  spolu nespojí.

# 1.0.6

- Tisk, který Watcher viděl celý, odečte Noozy po zapnutí počítače samo, i když AMS přepnul na záložní cívku.
- `print_finished` obsahuje i sloty a cívky, ze kterých se tisklo.
- Během tisku Bambu drží Watcher jedno spojení a jen poslouchá. Tiskárnu to zatěžuje méně a zachytí se každé
  přepnutí AMS.

# 1.0.5

- Watcher si pamatuje sloty, ze kterých se během tisku tisklo. Když AMS přepne na záložní cívku, Noozy se při odečtu
  zeptá, které cívky se dotiskly.

# 1.0.4

- Tisk poslaný z Orcy se už nezapíše dvakrát nebo třikrát.
- Soubor, který se do tiskárny jen nahrál a netiskl, se nenabízí jako tisk.
- Změny stavu tiskárny jsou vidět v záznamu na stránce Watcheru.

# 1.0.3

- Databáze 36. Aktualizuj spolu s Noozy v počítači.

# 1.0.2

- Databáze 35. Aktualizuj spolu s Noozy v počítači.

# 1.0.1

- Po zapnutí počítače se Watcher připojí do 10 s, dřív to mohlo trvat i minutu.

# 1.0.0

- První verze: Bambu, Klipper/Moonraker, OctoPrint, PrusaLink, Creality a Elegoo.
