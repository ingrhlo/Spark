# Spark-1060
# Gruppe 28 Vår 2024

Vi har inkludert to filer i prosjektets github-side, FOKUSLAMPE og fokuslampe_forenklet. 

**FOKUSLAMPE** er den ferdige koden som tilhører det faktiske produktet. Her er alle intervallene 

**fokuslampe_forenklet** er en forenklet kode med kortere intervaller og viser en mer forenklet versjon av produktet. 

Lenke til nettsiden: https://www.uio.no/studier/emner/matnat/ifi/IN1060/v24/prosjektgrupper/spark/

**BESKRIVELSE:**

Kretsen vi har satt sammen inneholder en RGB LED-stripe, en bryter, en knapp, en Arduino UNO og et breadboard. Bryteren og knappen brukes til å kontrollere LED-stripens oppførsel.

Bryteren har vi inkludert i koden ved å omringe hele loopen med en if-else statements, der formålet er å kjøre programmet, eller avslutte programmet. 
Altså skru på lampen, eller av lampen. 
På innsiden av denne if-else setningen, består If-delen av flere if setninger som forteller hva systemt skal gjør når knappen interageres med. 
Når knappen trykkes ned på vil den starte en timer, og kjøre intervallene i faser gjennom “Switch-Case”-metoden. 
Vi har brukt denne metoden for å få et strukturert tilnærming til tidsintervallene sammen med tilsvarende farge. 
slik at vi kunne gå inn i koden og endre på farger og tidsintervallet dersom det var behov for det. 
Den “faller” ned gjennom fasene(case) ved at variabel phase vil bli benyttet som en counter variabel, slik at vi kan bestemme hvor programmet skal hoppe til i koden. 
LED-stripen vil endre på fargen fram fase 13, deretter vil den be brukeren om å interagere med kulen, for å gjøre videre beslutninger. 
Om lampen skal være i normal modus, eller resette og gå tilbake til fase 0. 
Da vil programmet kjøre den samme prosessen om igjen.

**EKSTERNE BIBLIOTEKER:**

Vi har tatt i bruk Adafruit_NeoPixel.h, som er et eget bilbiotek tilhørende NeoPixel. Dette biblioteket brukes for å kontrollere LED-stripen.

