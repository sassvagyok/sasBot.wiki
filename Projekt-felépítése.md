## Parancsok tulajdonságai
### Slash parancs tulajdonságok:
- `name: string`: a parancs neve, ami regisztrálva lesz
- `description: string`: a parancs kijelzett leírása
- `info: string`: a parancs hosszabb leírása, ami csak egyes esetekben lesz megjelenítve
- `dm_permission: boolean`: futtatható-e a parancs privát üzenetben
- `permission: PermissionFlagBits`: a felhasználó ezzel a jogosultsággal használhatja a parancsot
- `has_embed: boolean`: küld-e a parancs beágyazott üzenetet
### Context menü parancs tulajdonságok:
- `name: string`: a parancs neve, ami regisztrálva lesz
- `type: ApplicationCommandType`: ilyen típuson használható a parancs
- `dm_permission: boolean`: futtatható-e a parancs privát üzenetben

## Eventek
### Kliens eventek:
- clientReady:
    - mongoose csatlakozás
    - időzítők elindítása
    - statisztikák kiírása
    - frissítések keresése
- interactionCreate:
    - slash parancsok kezelése
    - context menü parancsok kezelése
    - hibák logolása
    - parancs használati statisztikák rögzítése
    - modal kezelés
### Guild eventek:
- Itt van kezelve a bemutatkozó üzenet, illetve számos parancs által konfigurált funkció (Autoroles/Saveroles/Farewell/Welcome/Customcommand)
### Distube eventek:
- Itt vannak kezelve a zenelejátszás eventjei

## Handler
### CommandHandler:
- A slash, context menü és egyedi parancsok regisztrációját végzi