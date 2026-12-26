<p align="center"><img src="icona.png" width="160" alt="Icona di Pixeltown Zombie!"></p>

# Pixeltown Zombie!

Scrivi il nome di un paese o di una città vera e prova a sopravvivere alle ondate di zombie per le sue strade, in scala 1:1 e in pixel-art.

## ▶️ [Gioca subito nel browser](https://d-games-dev.github.io/pixeltown-zombie/)

## ⬇️ [Scarica il gioco](../../releases/latest/download/Pixeltown-Zombie.html)

Il gioco è un unico file HTML: scaricalo e aprilo con un doppio clic. Non si installa nulla.

**Serve:** un PC con mouse e tastiera (o un controller), Chrome, Edge o Firefox aggiornati e una connessione a internet, perché le mappe si scaricano al momento.

## Come funziona

- La prima ondata parte da sola pochi secondi dopo l'inizio. A ogni ondata gli zombie sono di più, più resistenti e scattano più spesso.
- Si comincia a **mani nude**. Le armi sono sparse per le strade, segnalate da un raggio di luce gialla, e in alcune delle case con la porta rossa. Sulla mappina compaiono in azzurro quando sono vicine, le munizioni in verde. Gli zombie non sono segnati: tieni gli occhi aperti.
- Si portano **due armi** alla volta. Le casse di munizioni si raccolgono passandoci sopra, e a volte le lasciano gli zombie.
- Tre colpi ravvicinati e sei finito. Se resti al sicuro per qualche secondo, la salute torna.
- Gli zombie scavalcano le siepi, entrano nelle case e salgono le scale: nessun posto è sicuro.

## Giocare con gli amici

Si può giocare in cooperativa **fino a 4**, ognuno dal suo computer.

1. Chi ospita entra in un paese, apre il menu di pausa e preme **Gioca con gli amici**: compare un codice di 5 caratteri.
2. Gli altri aprono il gioco, scrivono il codice nella schermata iniziale e premono **Unisciti**. Ricevono la mappa da chi ospita.

- Prima di giocare, con **Personaggio** scegli nome, sesso, capelli, pelle e vestiti.
- Chi viene abbattuto resta a terra 45 secondi: un compagno può rianimarlo tenendo premuto **E** (X / Quadrato). Altrimenti rientra all'ondata dopo.
- Sulle auto si sale insieme, sulle moto in due.
- In compagnia il gioco non va in pausa. Se chi ospita chiude, gli altri continuano da soli.

I computer si collegano direttamente tra loro, quindi gioca solo con persone di cui ti fidi. Un servizio pubblico gratuito (PeerJS) li fa incontrare. Alcune reti, come quelle di scuole e uffici, possono bloccare il collegamento.

## Armi

| Arma | Tipo | Caricatore |
|---|---|---|
| Beretta 92 | pistola | 15 |
| M1 Garand | fucile semiautomatico | 8 |
| MAB 38 | mitra | 30 |
| MG 42 | mitragliatrice | 75 |

I colpi alla testa fanno da 2 a 3 volte il danno.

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
| F | colpo ravvicinato |
| E | raccogli un'arma, sali o scendi da auto e moto, accarezza un gatto |
| W S, A D, Spazio | alla guida: gas e freno, sterzo, freno a mano |
| 1, 2, 3 | prima arma, seconda arma, mani nude |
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
| X / Quadrato | raccogli l'arma, sali o scendi dai veicoli, altrimenti ricarica |
| RT e LT / R2 e L2, levetta sinistra | alla guida: gas e freno, sterzo |
| Y / Triangolo | cambia arma |
| A / Croce | salta |
| B / Cerchio | accarezza un gatto |
| Croce direzionale su, giù | terza persona, mappa grande |
| Start / Options | pausa |

Sensibilità, mira assistita e vibrazione si regolano nel menu di pausa.

Nelle opzioni ci sono atmosfera (crepuscolo, notte, giorno), neve, alberi, musica e volumi.

## Cosa è reale

- **Ovunque:** strade, nomi delle vie, pianta degli edifici, quote del terreno e alberi, dove i dati esistono.
- **In Emilia-Romagna anche:** altezza degli edifici, colore dei tetti, foto aerea del terreno e quote più precise.
- **Inventati:** zombie, armi, veicoli e gatti, interni delle case, colore dei muri, finestre, porte e forma dei tetti.

Il primo caricamento di un posto può richiedere qualche minuto.

## Fonti e crediti

- Mappe: © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright) (ODbL), tramite Nominatim, Photon e Overpass
- Mappa iniziale: OpenFreeMap © [OpenMapTiles](https://www.openmaptiles.org/), Data from OpenStreetMap
- Foto aerea AGEA 2020, altezze DBTR e quote DTM 5x5: Regione Emilia-Romagna
- Altezza degli alberi: Meta e World Resources Institute, distribuita da Taylor Geospatial su Source Cooperative (CC BY)
- Quote nel resto del mondo: Terrain Tiles, Mapzen / AWS
- Librerie: [three.js](https://github.com/mrdoob/three.js), [geotiff.js](https://github.com/geotiffjs/geotiff.js) e [PeerJS](https://github.com/peers/peerjs) (licenza MIT)

Musica, suoni e grafica originali. Codice realizzato con l'aiuto di Claude.
