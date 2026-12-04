# 1.0.6

- K tisku se zapíše, jestli ho Watcher viděl celý, stav slotů AMS při konci a která cívka byla ve kterém slotu.
  Noozy na PC pak po zapnutí odečte tisk sám - i tisk, při kterém AMS dotiskl víc cívek (dotištěné spotřebuje,
  zbytek z poslední cívky), když cívky jsou pořád tam, kde byly při konci tisku.
- Sledování, které se uprostřed tisku přeruší, se za „viděný celý" nepočítá.
- Událost `print_finished` v Home Assistantu nese i `spools` (slot, cívka, jestli se z ní tisklo) a `used_slots`.
- Během tisku Bambu drží Watcher jedno spojení a jen poslouchá změny (žádné opakované vyžádání celého stavu) - zachytí
  každé přepnutí AMS a tiskárnu zatěžuje méně než dotaz jednou za 30 s. Když tiskárna spojení nepřijme, vrátí se k dotazům.

# 1.0.5

- K tisku se zapíšou sloty AMS / brány, ze kterých tiskárna během tisku tiskla. Když AMS dotiskne cívku a přepne
  na záložní, Noozy se při odečtu zeptá na dotištěné cívky a automatický odečet z jedné cívky nepustí.

# 1.0.4

- Tisk z Orcy se v Noozy nezapíše dvakrát až třikrát (soubor zachycený na kartě během nahrávání, pak znovu celý,
  pak živě viděný konec). Watcher k tisku zapíše podpis souboru na kartě, takže ho PC po zapnutí nenabídne znovu.
- Soubor jen odeslaný do tiskárny (bez tisku), když ho Watcher sledoval, se nenabízí jako tisk.
- Změny stavu tiskárny se zapisují do záznamu na stránce Watcheru (hledáme falešně viděné konce tisků).

# 1.0.3

- Databáze 36 (Noozy na PC: projekty, zákazníci u zakázek, štítky). Aktualizujte spolu s PC.

# 1.0.2

- Databáze 35 (Noozy 1.0.35 na PC: „Jen nacenění“ u soukromých zakázek). Aktualizujte spolu s PC.

# 1.0.1

- Po zapnutí PC se Watcher připojí do 10 s (dřív až za minutu, když bylo PC delší dobu vypnuté).
  Síť prohledává nejvýš jednou za minutu.

# 1.0.0

- První verze: hlídání tiskáren 24/7 (Bambu, Klipper/Moonraker, OctoPrint, PrusaLink, Creality, Elegoo), zápis každého tisku,
  předání do Noozy na PC, webová stránka v postranním panelu HA.
