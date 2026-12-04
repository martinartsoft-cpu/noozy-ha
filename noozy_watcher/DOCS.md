# Noozy Watcher

Česky · [English](#english)

Watcher běží v Home Assistantu a hlídá tiskárny i ve chvíli, kdy je počítač s Noozy vypnutý. Zapíše každý tisk,
i ten spuštěný z Bambu Handy nebo z cloudu, i krátký a zrušený. Když pak zapneš počítač, tisky na tebe počkají
v Noozy v Tiscích k odečtu.

Watcher sám nic neodečítá, to dělá Noozy v počítači. Když Watcher viděl tisk od začátku do konce, ví i to, ze kterých
slotů AMS se tisklo a jaké cívky v nich byly. Takový tisk pak Noozy odečte samo, i když AMS během tisku přepnul
na záložní cívku. Podmínka je, že cívky jsou pořád tam, kde byly na konci tisku. Jinak tisk počká, až ho odečteš
ručně. Každý odečet najdeš v Historii odečtů a jde vrátit.

## Instalace

1. V Home Assistantu: Nastavení → Aplikace → Obchod s aplikacemi → ⋮ → Repozitáře a přidej
   `https://github.com/martinartsoft-cpu/noozy-ha`.
2. Nainstaluj Noozy Watcher a spusť ho. V levém panelu se objeví Noozy Watcher.
3. V Noozy v počítači: Nastavení → Telefon a sync → Přidat Noozy Watcher → Zkopírovat odkaz.
4. Odkaz vlož na stránku Watcheru a klikni na Spárovat. Odkaz platí 2 minuty.

Watcher si z počítače vezme kopii dat a nastavení tiskáren, v počítači se nic nemění. Watcher a Noozy v počítači
musí mít stejnou verzi databáze, takže je aktualizuj spolu. Když se verze liší, Watcher napíše, co aktualizovat.

## Entity v Home Assistantu

Pokud máš Mosquitto broker, Watcher sám založí zařízení Noozy Watcher:

- `<tiskárna> <slot>` - kolik gramů zbývá na cívce ve slotu. Počítá se se skladem z Noozy a s tisky, které ještě
  čekají na odečet. V atributech je výrobce, materiál, barva a ID cívky.
- `<tiskárna> - málo filamentu` - zapne se, když začne tisk, na který filament nestačí. Gramy bere ze souboru
  na tiskárně (zatím Bambu a Creality) a počítá i se záložní cívkou stejného filamentu v AMS.
- `<tiskárna> - tisk` - události `print_finished` a `filament_short`. U `print_finished` jsou i sloty a cívky,
  ze kterých se tisklo (`spools`, `used_slots`).
- `Tisky k odečtu` - kolik tisků čeká.

K tomu je tu hotový blueprint **Noozy - málo filamentu před tiskem**. Pošle upozornění a když chceš, tisk pozastaví
tlačítkem pauzy z integrace tiskárny. Pauzu dá jen u cívky, která je zvážená, ne u odhadu. Import: Nastavení →
Automatizace → Blueprinty → Importovat blueprint a adresa souboru `blueprints/automation/noozy/noozy_filament_check.yaml`.

## Dobré vědět

- Přístupové kódy tiskáren jsou v datech Watcheru nešifrované, chrání je oprávnění Home Assistantu.
  Záloha HA je obsahuje.
- Stránka Watcheru jde otevřít jen přes Home Assistant, ne přímo z domácí sítě.
- Zrušit párování smaže kopii dat i nastavení tiskáren. Tisky, které ještě nedošly do počítače, se ztratí.
- Bambu A1 a P1 zvládnou jen pár spojení naráz. Mimo tisk se Watcher ptá jednou za 30 s a hned se odpojí.
  Během tisku drží jedno spojení a jen poslouchá, takže zachytí každé přepnutí AMS.

---

## English

The Watcher runs in Home Assistant and keeps an eye on your printers even while the PC with Noozy is off. It records
every print, including prints started from Bambu Handy or the cloud, and short or cancelled ones. When you switch the PC
on, the prints are waiting in Noozy under Prints to deduct.

The Watcher itself never deducts anything, Noozy on the PC does. If the Watcher saw a print from start to finish, it also
knows which AMS slots were used and which spools were in them. Noozy then deducts that print by itself, even if the AMS
switched to a backup spool during the print, as long as the spools are still where they were when the print ended.
Otherwise the print waits for you. Every deduction shows up in the Deduction history and can be undone.

### Installation

1. In Home Assistant: Settings → Apps → App store → ⋮ → Repositories and add
   `https://github.com/martinartsoft-cpu/noozy-ha`.
2. Install Noozy Watcher and start it. Noozy Watcher shows up in the sidebar.
3. In Noozy on the PC: Settings → Phone and sync → Add Noozy Watcher → Copy link.
4. Paste the link on the Watcher page and click Pair. The link is valid for 2 minutes.

The Watcher takes a copy of the PC data and printer settings, nothing changes on the PC. The Watcher and Noozy on the PC
need the same database version, so update them together. If they differ, the Watcher tells you what to update.

### Home Assistant entities

With the Mosquitto broker installed, the Watcher creates a Noozy Watcher device:

- `<printer> <slot>` - grams left on the spool in the slot, from the Noozy stock minus prints still waiting
  to be deducted. Attributes: brand, material, colour, spool ID.
- `<printer> - low filament` - turns on when a print starts and the filament won't be enough. Grams come from the file
  on the printer (Bambu and Creality for now), a backup spool of the same filament in the AMS counts too.
- `<printer> - print` - `print_finished` and `filament_short` events. `print_finished` also lists the slots and spools
  used (`spools`, `used_slots`).
- `Prints to deduct` - how many prints are waiting.

There's also a ready-made blueprint, **Noozy - low filament before printing**. It sends a notification and, if you want,
pauses the print with the pause button of your printer integration. It only pauses for a weighed spool, not an estimate.
Import it via Settings → Automations → Blueprints → Import blueprint with the URL of
`blueprints/automation/noozy/noozy_filament_check.yaml`.

### Good to know

- Printer access codes are stored unencrypted in the Watcher data, protected by Home Assistant permissions.
  HA backups include them.
- The Watcher page only opens through Home Assistant, not directly from your network.
- Unpair deletes the data copy and printer settings. Prints that haven't reached the PC yet are lost.
- Bambu A1 and P1 only handle a few connections at once. Outside of prints the Watcher asks every 30 s and disconnects.
  During a print it keeps one connection and only listens, so it catches every AMS switch.
