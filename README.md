# Lemion OS

Lemion OS är en experimentell operativsystems-prototyp. Den här repo:n innehåller en minimal grundstruktur och en plan för hur vi kan ta oss vidare steg för steg.

## Mål
- Skapa en liten, lärorik OS-kodbas som är lätt att bygga ut.
- Hålla dokumentation och roadmap tydlig så att vi kan iterera snabbt.

## Nästa steg (förslag)
1. Bestäm målarkitektur (t.ex. x86_64 eller RISC-V).
2. Välj språk för kärnan (t.ex. C, Rust, eller Zig).
3. Bestäm boot-strategi (t.ex. UEFI + limine, eller multiboot).
4. Skapa en minimal "hello world"-kärna som kan startas i QEMU.

## Hur du vill gå vidare
Säg gärna:
- Vilken arkitektur du vill stödja.
- Vilket språk du vill skriva kärnan i.
- Om du vill köra via QEMU eller en annan emulator.
- Vilken typ av funktioner du vill prioritera (t.ex. textutskrift, minneshantering, drivrutiner).

När jag har dessa svar kan jag skapa en konkret kodbas åt dig.
