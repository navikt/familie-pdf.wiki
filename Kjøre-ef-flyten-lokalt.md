
Av og til er det nødvendig å kjøre ting lokalt for testing. Dette er kanskje ikke den mest elegante metoden, men her er en steg-for-steg-oppskrift som kan hjelpe deg:

Forberedelser
Les README-filene nøye: Start med å sette opp alle applikasjonene som beskrevet i deres respektive README-filer.

Steg for å kjøre opp nødvendige repoer
Følg instruksjonene nedenfor for hvert repo:
fakedings
Bruk branch: main.

Hvis den nyeste commiten på main krasjer, kjør følgende kommando i terminalen for å rulle tilbake én commit:
git reset HEAD~1
og for å oppdatere pakkene kjører du:
 gradle run 
familie-ef-mottak
Bruk branch: main.
familie-ef-soknad-api
Bruk branch: fakedings.
Hvis det ikke allerede er gjort, sørg for å hente inn de siste endringene fra main.
familie-ef-soknad
Gjør følgende tilpasninger i koden:
I filen tokenproxy.tsx, oppdater variabelen url til følgende:

const url = `http://localhost:8080/fake/tokenx?client_id=${clientId}&aud=${audience}&acr=Level4&pid=31458931375`;
I filen SendSøknad, endre følgende linje for å aktivere den nye flyten:
const skalViseNyKnapp = toggles[ToggleName.visNyInnsendingsknapp] || true;
Når endringene er gjort, gå til følgende URL i nettleseren:

http://localhost:3000/familie/alene-med-barn/soknad/
Her skal du kunne sende inn en søknad lokalt.

Ekstra applikasjoner
Om nødvendig, kjør også opp følgende applikasjoner:
familie-pdf
spire-nav-pdf-kvittering