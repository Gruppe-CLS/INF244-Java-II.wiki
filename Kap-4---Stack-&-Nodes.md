# Stack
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

# Oppgaven
Vi skal lage en Stack som skal fylles med en menge med `String`. Alle elementer som legges til i Stack'en får også en peker(node) som henviser til neste element i listen. 

## Metodene
Vi skal lage følgende metoder for Stack'en: `pop()` som henter ut og sletter det øverste elementet. `peep()` som kun viser det siste elementet uten å slette det. Og til slutt, `push()` som legger til et nytt element. 

## Nestede klasser
I denne oppgaven skal vi benytte oss av nestede klasser. Det finnes to typer nestede klasser, statiske og non-static. Vi skal bruke en `non-static nested class` som da heter "inner class". 

### Hvorfor nestede klasser?
Det er en måte å logisk gruppere klasser som kun er i bruk på ett sted. F.eks om en klasse kun blir bruk av en annen klasse så er det logisk å holde de to samlet. 

Det øker også innkapsling betraktelig, der klasse B kan få tilgang til data som ligger som `private` i klasse A. Og vi vil på den måten også klare å holde klasse B skjult for omgivelsene.

Koden blir også mer lesbar, og lettere å vedlikeholde.

I koden vår vil det se slik ut:
`public class Stakk <Type>{`
    
    `// En indre klasse (node)`
    `private class Node<Type> {`
        `private Node<Type> neste = null;`
        `private Type objekt;`
        
        `// Contstrukta`
        `private Node(Type objekt, Node<Type> neste) {`
            `this.objekt = objekt;`
            `this.neste = neste;`
        `}`
    `}`
`}`