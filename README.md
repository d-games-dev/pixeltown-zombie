<p align="center"><img src="icona.png" width="160" alt="Icona di Pixeltown Zombie!"></p>

# Pixeltown Zombie!

Scrivi il nome di un paese o di una città vera e prova a sopravvivere alle ondate di zombie per le sue strade, in scala 1:1 e in pixel-art.

## ▶️ [Gioca subito nel browser](https://d-games-dev.github.io/pixeltown-zombie/)

## ⬇️ [Scarica il gioco](../../releases/latest/download/Pixeltown-Zombie.html)

Il gioco è un unico file HTML: scaricalo e aprilo con un doppio clic. Non si installa nulla.

**Serve:** un PC con mouse e tastiera (o un controller), Chrome, Edge o Firefox aggiornati e una connessione a internet, perché le mappe si scaricano al momento.

## Come funziona

- La prima ondata parte da sola pochi secondi dopo l'inizio. A ogni ondata gli zombie sono di più, più resistenti e scattano più spesso.
- Ogni partita comincia in un punto a caso della zona scelta.
- Ogni tanto, a sorpresa, dopo un'ondata arriva una **tregua**: un minuto senza zombie per esplorare e fare acquisti.
- Si comincia a **mani nude**. Le armi sono sparse per le strade, segnalate da un raggio di luce gialla, e in alcune delle case con la porta rossa. Sulla mappina compaiono in azzurro quando sono vicine, le munizioni in verde e le granate in rosso. Gli zombie non sono segnati: tieni gli occhi aperti.
- Si portano **due armi** alla volta. Le casse di munizioni si raccolgono passandoci sopra, e a volte le lasciano gli zombie.
- Tre colpi ravvicinati e sei finito. Se resti al sicuro per qualche secondo, la salute torna.
- Gli zombie scavalcano le siepi, entrano nelle case e salgono le scale: nessun posto è sicuro.
- Nelle case visitabili le finestre sono vere: si vede fuori e si può sparare o lanciare granate dall'interno. Gli zombie passano solo dalla porta.
- Le **granate** si trovano in giro come le armi, per strada e nelle case: ogni cassa ne dà due e se ne portano al massimo quattro. Si raccolgono passandoci sopra e non occupano il posto di un'arma. Attento a non restare vicino allo scoppio.

## Bauli, soldi tallici e stazioni

- In **ogni casa visitabile c'è un baule**, e qualcuno, raro, è all'aperto. Può contenere soldi tallici, un'arma bianca o una pistola, oppure essere vuoto. I bauli non sono segnati sulla mappa: bisogna cercarli.
- Il numero di case visitabili si adatta alla zona: in città se ne aprono solo alcune, ben distribuite, mentre in campagna si aprono quasi tutte. Dove le case sono poche, i bauli sono più ricchi. Nei paesi in pendenza le case hanno qualche gradino davanti alla porta.
- Dentro ci sono quasi sempre **soldi tallici**, a volte un'arma bianca o una pistola, a volte niente. Cambiano a ogni partita.
- Con i soldi tallici si compra alle tre **stazioni**, grandi cassoni lontani fra loro, segnati sulla mappa grande (M): Caserma (C), Officina (O) e Laboratorio (L). Vendono tutte le armi comuni e tre armi speciali ciascuna.
- Mentre il menù della stazione è aperto il gioco **non si ferma**.
- Le munizioni delle armi speciali si comprano solo alle stazioni. Motosega e lanciafiamme non ne hanno bisogno: la carica si consuma usandole e si rifà da sola quando smetti. Se la svuoti del tutto, devi aspettare che torni al 40%.

## Bibite

In ogni mappa ci sono **due distributori**, sempre dentro una casa visitabile e segnati sulla mappa grande (M) con una **B**. Se la zona ha dei negozi, uno dei due è lì dentro. Ognuno vende quattro bibite, e se ne possono avere al massimo **tre**: l'effetto dura finché non muori.

| Bibita | Soldi tallici | Effetto |
|---|---|---|
| Ogre Stout | 1250 | reggi 5 colpi invece di 3 |
| Tallic Water | 850 | il fiato torna il 30% più in fretta |
| Angel Fizz | 1000 | rianimi in 2 secondi invece di 3; da solo, ti rialzi una volta e poi sparisce |
| Sacrificial Twig | 1250 | se muori riparti da un altro punto e i tuoi resti conservano armi e bibite, tranne la Twig |
| Quick Fizz | 850 | ricarichi il 40% più in fretta |
| Mule Kick | 1500 | porti tre armi (1, 2, 3; le mani sono il 4) |
| Rage Brew | 1500 | +30% ai danni di armi da fuoco e speciali |
| Mimic Tear | 2500 | una tua copia spettrale ti segue e combatte con l'arma che hai in mano; ha il doppio della tua vita e se muore sparisce |

- In compagnia, la Sacrificial Twig vale quando nessuno ti rianima: rientri all'ondata dopo e puoi andare a riprendere le tue cose. Se cadete tutti, la partita finisce.

## Giocare con gli amici

Si può giocare in cooperativa **fino a 4**, ognuno dal suo computer.

1. Chi ospita entra in un paese, apre il menu di pausa e preme **Gioca con gli amici**: compare un codice di 5 caratteri.
2. Gli altri aprono il gioco, scrivono il codice nella schermata iniziale e premono **Unisciti**. Ricevono la mappa da chi ospita.

- Prima di giocare, con **Personaggio** scegli nome, sesso, capelli, pelle e vestiti.
- Chi viene abbattuto resta a terra 45 secondi: un compagno può rianimarlo tenendo premuto **E** (X / Quadrato). Altrimenti rientra all'ondata dopo.
- Tutti devono avere la stessa versione del gioco.
- I soldi tallici vanno a chi apre il baule.
- Sulle auto si sale insieme, sulle moto in due.
- In compagnia il gioco non va in pausa. Se chi ospita chiude, gli altri continuano da soli.

I computer si collegano direttamente tra loro, quindi gioca solo con persone di cui ti fidi. Un servizio pubblico gratuito (PeerJS) li fa incontrare. Se la vostra rete blocca il collegamento diretto, dopo pochi secondi il gioco passa da solo da un ripetitore pubblico gratuito (EMQX, HiveMQ o Eclipse): i dati della partita viaggiano cifrati, con un po’ di ritardo in più. Dovete avere tutti la stessa versione del gioco.

## Armi

| Arma | Tipo | Caricatore | Soldi tallici |
|---|---|---|---|
| Beretta 92 | pistola | 15 | 50 |
| M1 Garand | fucile semiautomatico | 8 | 100 |
| MAB 38 | mitra | 30 | 120 |
| Franchi SPAS-12 | fucile a pompa | 8 | 200 |
| FN FAL | fucile semiautomatico | 20 | 220 |
| Beretta AR70 | fucile d'assalto | 30 | 250 |
| AK-47 | fucile d'assalto | 30 | 280 |
| MG 42 | mitragliatrice | 75 | 450 |
| Granata | | | 30 |

| Arma speciale | Dove | Soldi tallici | Cosa fa |
|---|---|---|---|
| Doppie Uzi | Caserma | 1010 | una per mano, velocissime, non si mira |
| Lanciarazzi | Caserma | 1520 | spazza via un gruppo, ma ferisce anche te |
| Minigun | Caserma | 1860 | una pioggia di colpi, ma ti rallenta |
| Motosega | Officina | 680 | fa a pezzi da vicino, si ricarica da sola |
| Sparachiodi | Officina | 850 | silenziosa, inchioda gli zombie sul posto |
| Lanciafiamme | Officina | 1350 | incendia tutti quelli davanti a te, si ricarica da solo |
| Cannone congelante | Laboratorio | 1180 | li congela: poi vanno in frantumi |
| Cannone a onda d'urto | Laboratorio | 1690 | li scaraventa via |
| Fucile Tesla | Laboratorio | 2030 | la scarica salta da uno all'altro |

Se possiedi già un'arma, alla stazione ne compri le munizioni a circa il 15% del prezzo.

Le **armi bianche** (mazza chiodata, martello, piede di porco, machete, ascia e la rara katana) si trovano solo nei bauli. Sostituiscono i pugni e non occupano uno dei due posti.

I colpi alla testa fanno molto più danno, e quello decisivo la fa esplodere. Il fucile a pompa è micidiale da vicino, si ricarica una cartuccia alla volta e si può sparare anche a metà ricarica.

## Auto e moto

In giro ci sono poche auto e moto, tutte guidabili: nei parcheggi reali, ai distributori, davanti a garage e negozi, lungo i marciapiedi. Sulla mappa le auto sono viola e le moto arancioni.

Investire gli zombie funziona, ma ogni urto rovina il motore: quando arriva a zero il veicolo è fuori uso. In auto sei più protetto che in moto, ma da fermo non sei al sicuro. Mentre guidi non puoi sparare.

## Comandi

| Tasto | Azione |
|---|---|
| W A S D | cammina |
| Maiusc | corri, finché hai fiato |
| Spazio | salta |
| Clic sinistro | spara, o tira pugni |
| Clic destro | mira |
| R | ricarica |
| G | lancia una granata |
| F | colpo ravvicinato |
| E | raccogli un'arma, apri bauli e stazioni, sali o scendi da auto e moto, accarezza un gatto |
| W S, A D, Spazio | alla guida: gas e freno, sterzo, freno a mano |
| 1, 2, 3 | prima arma, seconda arma, mani o arma bianca |
| Q o rotella | cambia arma |
| V | prima / terza persona |
| M | mappa grande |
| N | musica sì / no |
| P | grandezza dei pixel |
| Esc | pausa e opzioni |

### Con il controller

Collegalo e premi un tasto: il gioco lo riconosce da solo. Funziona anche nei menu.

| Xbox / PlayStation | Azione |
|---|---|
| Levetta sinistra | cammina; premuta, corri |
| Levetta destra | guardati intorno; premuta, colpo ravvicinato |
| RT / R2 | spara, o tira pugni |
| LT / L2 | mira |
| RB / R1 | lancia una granata |
| X / Quadrato | raccogli l'arma, apri bauli e stazioni, sali o scendi dai veicoli, altrimenti ricarica |
| RT e LT / R2 e L2, levetta sinistra | alla guida: gas e freno, sterzo |
| Y / Triangolo | cambia arma |
| A / Croce | salta |
| B / Cerchio | accarezza un gatto |
| Croce direzionale su, giù | terza persona, mappa grande |
| Start / Options | pausa |

Sensibilità, mira assistita e vibrazione si regolano nel menu di pausa.

Nelle opzioni ci sono atmosfera (crepuscolo, notte, giorno), neve, alberi, musica e volumi.

## Se va a scatti

- Controlla che nel browser sia attiva l'**accelerazione grafica** (Impostazioni, voce Sistema). Il menu di pausa mostra quale scheda grafica è in uso e avvisa se non ce n'è una.
- Nel menu di pausa abbassa la **Qualità grafica** oppure il numero di alberi.
- In una grande città scegli una zona più piccola: meno edifici da caricare, meno memoria occupata.
- "Mostra i fotogrammi al secondo" fa vedere quanto è fluido il gioco: 60 è l'ideale.

## Cosa è reale

- **Ovunque:** strade, nomi delle vie, pianta degli edifici, quote del terreno e alberi, dove i dati esistono.
- **In Emilia-Romagna anche:** altezza degli edifici, colore dei tetti, foto aerea del terreno e quote più precise.
- **Inventati:** zombie, armi, bauli, stazioni, veicoli e gatti, interni delle case, colore dei muri, finestre, porte e forma dei tetti.

Il primo caricamento di un posto può richiedere qualche minuto.

## Fonti e crediti

- Mappe: © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright) (ODbL), tramite Nominatim, Photon e Overpass
- Mappa iniziale: OpenFreeMap © [OpenMapTiles](https://www.openmaptiles.org/), Data from OpenStreetMap
- Foto aerea AGEA 2020, altezze DBTR e quote DTM 5x5: Regione Emilia-Romagna
- Altezza degli alberi: Meta e World Resources Institute, distribuita da Taylor Geospatial su Source Cooperative (CC BY)
- Quote nel resto del mondo: Terrain Tiles, Mapzen / AWS
- Librerie: [three.js](https://github.com/mrdoob/three.js), [geotiff.js](https://github.com/geotiffjs/geotiff.js) e [PeerJS](https://github.com/peers/peerjs) (licenza MIT)

Musica, suoni e grafica originali. Codice realizzato con l'aiuto di Claude.
