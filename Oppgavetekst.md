Welcome to the friendlybutterflie wiki!

# 1    Folk
I denne oppgaven skal dere skrive et verktøy for å vise data om Norges befolkning.  Oppgaven benytter seg av utvalg fra tre datasett:
* Befolkning Datasett nummer 104857: http://data.ssb.no/api/v0/dataset/104857?lang=no
* Sysselsatte Datasett nummer 100145:http://data.ssb.no/api/v0/dataset/100145?lang=no
* Utdanning Datasett nummer 85432:http://data.ssb.no/api/v0/dataset/85432?lang=no

I oppgaven skal vi benytte modifiserte kopier av disse tre datasettene. Hver av filene kan lastes ned fra
* Beskrivelser http://wildboy.uib.no/~tpe056/folk/
* Befolkning http://wildboy.uib.no/~tpe056/folk/104857.json
* Sysselsatte http://wildboy.uib.no/~tpe056/folk/100145.json
* Utdanning http://wildboy.uib.no/~tpe056/folk/85432.json

Dere skal forfatte ett enkelt HTML-dokument som består av tre hoveddeler: navigasjon, hovedinnhold, ogbunntekst.

# 1.1    Hovedinnhold
Hovedinnhold skal bestå av fire blokkelementer (f.eks.div-elementer), men bare nøyaktig ett av dem skal tilenhver tid være synlig. De tre andre skal skjules ved hjelp av CSS og å tilskriveklassertil elementene. De fireelementene skal inneholde henholdsvis:

## Introduksjon
Introduksjonsteksten skal bestå av tekst som beskriver produktet deres. Det skal også inneholdelenker til SSB-sine offisielle sider, og en notis om at dataene kan inneholde feil.

## Oversikt
Oversikt skal vise alle kommunene med navn, kommunenummer, og siste måling av total befolkning(“Begge kjønn”).

## Detaljer 
Når dere viser detaljer skal dere i utgangspunktet vise ingen informasjon, men brukeren skal ha mulighet til å skrive inn et kommunenummer. Dersom brukeren skriver inn et riktig kommunenummer (altsået kommunenummer som dere har informasjon om) skal dere vise:
* Kommunens navn, kommunenummer, siste målte befolkning, siste målte statistikk for sysselsetingog høyere utdanning (antall og prosent).
* Etter disse punktvise detaljene skal dere også vise historisk utvikling i form av tabeller/lister forbefolkning, sysselsetting og utdanning.  I disse tabellene/listene kan dere velge selv om dere viserall data dere har, eller bare data for de årene som forekommer i alle datasettene.  Altså, dere kanbegrense årene dere viser data for til de årene som forekommer i alle tre datasett.

## Sammenligning
Som i detaljer skal dere i utgangspunktet ikke vise noen informasjon her, men brukeren skal kunne skrive inn to gyldige kommunenummer.  Når brukeren skriver inn dette, skal dere vise historiskdata for utvikling av sysselsetting for kjønnskategoriene “Menn” og “Kvinner” i begge kommunene. Forhvert år og for hver kjønnskategori, skal dere markere hvilken av kommunene som har høyest vekst iprosentpoeng.

# 1.2    Navigasjon og bunntekst
Øverst i dokumentet deres skal brukeren ha mulighet til å velge mellom de ulike elementene som skal vises.I bunnen av dokumentet ditt skal dere ha informasjon om at dette er en oppgavebesvarelse i emnet INFO134. Husk at dere må ikke inkludere identifiserende informasjon i denne karaktersatte oppgaven.

# 2    Presentasjon
Oppgaven  vil  ikke  evalueres  i  særlig  grad  på  estetiske  aspekter  utenom  et  krav  for  historiske  data  som  vibeskriver under og at dokumentet deres skal være generelt ryddig og oversiktelig.  Det skal ikke være unødvendig vanskelig å navigere og bruke.  Det skal være enkelt å vise de fire ulike alternativene i hovedinnholdet. Valget mellom disse fire skal være tilgjengelig for brukeren nær toppen av dokumentet eller skjermen. Måten ågjøre et valg på skal være intuitiv (f.eks. knapp, lenke, eller lignende). Vi stillerettkrav til hvordan historiske data vises til brukeren.  Når brukeren bruker en liten skjerm, skal historiske data (tall for en rekke år) presenteresvertikalt. Når brukeren bruker en stor skjerm, skal de historiskedataene presentereshorisontalt.

# 3    Data
Programmet deres skal laste ned data fra wildboy-URL-ene øverst i oppgaveteksten. Dere skal ikke laste innandre eksterne ressurser.  Dette inkluderer andre ressurser som dere laster opp til wildboyeller andre servere.

Dere skal skrive en konstruktør som skal fungere som grensesnitt mot hvert datasett.  Du kan velge hvor mange slike konstruktører du vil skrive (en, to, eller tre).  Datasettene har litt ulik struktur, så du kan derfor vurdere å skrive en for hvert datasett, men hvis du ønsker å implementere en generell løsning, kan det holde med én. 

Konstruktøren skal defineres med (minst) et parameter:  datasettets URL. Dersom dere finner det hensik-tsmessig, kan dere også definere den med ytterligere parametre.  Objektet som returneres skal i det minste ha følgende metoder:
**getNames** returnerer listen av alle kommunenavnene (som de fremtrer i datasettet).

**getIDs** returnerer listen av alle kommunenummerene. Merk at et kommunenummer er fire heltall, og Haldenskommunenummer er “0101”, altsåinkludertet ledende 0.  Det kan derfor være lurt å representere kommunenummer som tekstverdier, eller finne en annen løsning for dette.

**getInfo** som tar et kommunenummer som argument,  og returnerer informasjonen om denne kommunen fra dette datasettet.

**load** som klargjør og sender en forespørsel om å laste ned datasettet. Dersom objektet har egenskapen _onload_ med  en  funksjonsverdi  (se  under),  skal  denne  funksjonen  kalles  når  datasettet  er  lastet  inn,  tolket  ogobjektet er klart til å gi informasjon om datasettet via de forrige tre metodene.

Objektet som konstrueres skal også ha en egenskap _onload_ som i utgangspunktet er satt til å ha verdi _null_. Brukeren av objektet deres kan tilordne en funksjon til denne egenskapen. I så fall skal denne funksjonenkalles når objektet er klart til å gi informasjon om datasettet. For eksempel, anta at vi har skrevet en konstruktørfor hvert datasett. Anta også at befolkningsdata er det siste som lastes ned. Derfor kan vi anta at alle datasetteneer lastet ned når det datasettet er klart.  Anta videre at vi har to funksjoner, _enableNavigationButtons_ og _removeLoadingMessage_, som henholdsvis lar brukeren velge hvilket element som skal vises og som fjerner en melding eller animasjon som sier at dataene lastes inn. (Ingen av disse funksjonene er påkrevd i denneoppgaven.) Da kan vi se for oss følgende linjer med kode som implementerer denne oppførselen.

var befolkning= new Population(URL_wildboy_104857);
befolkning.onload= function() {
enableNavigationButtons();
removeLoadingMessage();
};
befolkning.load();

# 4    Rapport og øvrige filer

Sammen  med  løsningen  deres  skal  dere  levere  en  rapport.   I  denne  rapporten  skal  dere  beskrive  hver  fil  ibesvarelsen kort (en/to setninger).I rapporten skal dere også besvare følgende spørsmål:

1.  Lastes datasettene ned samtidig eller etter hverandre av deres program?   Begrunn svaret ditt.   Henvisgjerne til koden og forklar når de tre forespørslene blir sendt.  (Du trenger ikke å rettferdiggjørehvorforderes program laster inn dataene på denne måten.)

2.  Hvordan vet programmet deres når det tredje (siste) datasettet er lastet ned. Begrunn svaret deres. (Henvisgjerne til en variabel, eller et sted i koden der dette er sikkert.)

3.  På små skjermer skal de historiske dataene presenteres vertikalt.  På store skjermer skal de presentereshorisontalt. Forklar hvordan dere har løst dette. (Henvis gjerne til CSS-koden deres.)

4.  Har alle tre datasett nøyaktig de samme kommunene?  Forklar kort hvordan dere fant dette svaret.  Dere trenger ikke å legge ved ekstra kode hvis dere har skrevet kode for å svare på dette spørsmålet, men bareforklare fremgangsmåten deres.Rapporten sammen med HTML-dokumentet og alle de nødvendige CSS- og JavaScript-filene skal leveresi én zip-fil via Inspera (https://vurdering.uib.no/).  Det vil bli publisert informasjon om fremgans-måte på mittuib. Dere kan levere mer enn en gang. Bare siste innlevering vil bli vurdert