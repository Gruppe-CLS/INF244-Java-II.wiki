### Stack
I oppgaven til kap 4 skal vi lage en Stack helt fra bunnen av, med noen enkle metoder og vise det frem grafisk. 
***

Kap 4 omhandler abstrakte datatyper(ADT), og snakker mest om ulike samlinger måter vi kan oppbevare de. De tre foskjellige samlingene(ADT) er: _Menge(set), Bag(Buckets)_ og _Graf(Noder)_. Kapittelet tar for seg Grafer som videre blir kalt for _trær_, og vi får en rask gjennomgang av de ulike typene trær:
* Liste (LinkedList): Et element inneholder en _peker_ til neste. Siste element har `null` som verdi
* Stack: LIFO, siste element inn er første ut. 
(De andre bryr vi oss ikke mer)

## Array
Vi kjenner godt til Array fra før. En array har en fastsatt størrelse og kan ikke endres etter at den har blitt opprettet. Om vi ønsker å legge til flere elementer enn vi har tilgjengelig må vi lage en ny array og kopiere alt innhold over i den nye. Og hvis vi ikke bruker all plassen, så ender vi opp med en Array med tomme plasser, og dette tar plass i RAM ettersom plassene allerede er satt av, uavhengig om plassen er i bruk. 

## Forskjellen
Altså må vi velge mellom tid eller plass når vi velger mellom Liste eller Array. En array er rask ettersom vi vet hvor alt er til enhver tid, men den er IKKE fleksibel. Mens en Liste bruker lengre tid på å legge til eller finne frem, så er den dynamisk, og vi går aldri fult. Og etterlater heller ingen ubrukt plass. 

## Relevante samlings-klasser
For de som tar INF244 bør følgene klasser læres:

Lister:
* LinkedList
* ArrayList
* Vector

Map:
* HashMap
* TreeMap

Set:
* TreeSet

### Oppgaven
I oppgaven skal vi lage en Stack fra bunnen av. 
