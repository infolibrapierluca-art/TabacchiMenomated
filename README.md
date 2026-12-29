# Tabaccheria Menomated

Gioco arcade a tempo in HTML/CSS/JavaScript, senza dipendenze: Giorgia Menomated è la cassiera di una tabaccheria e deve servire la fila di clienti prima che perdano la pazienza.

## Come si gioca

- Clicca il prodotto richiesto nel fumetto del cliente (oppure usa i tasti **1–8** da tastiera).
- Sigarette, accendino, cartine, gommose, liquirizia e lecca-lecca: più sei veloce, più punti e combo.
- Un cliente che se ne va arrabbiato fa calare la **pazienza** di Giorgia. A zero, serranda giù.
- A intervalli casuali arriva **Mariella** a chiedere un **CRUCIJOLLY** e fa scattare un **malus**:
  - *Chiacchiera senza fine*: gli altri clienti perdono pazienza 2,6× più in fretta
  - *Cerca il portafoglio*: Giorgia bloccata per 3 secondi
  - *Scaffali sottosopra*: i prodotti vengono rimescolati
  - *Nuvola di profumo*: gli ordini diventano illeggibili
  - *Paga in monetine da 1 cent*: −80 punti e −6 pazienza
- Ogni tanto arriva anche **Giovanni** (tuta blu scuro, capelli bianchi, scarpe bianche) che vuole **NPACHETTISIGARETTI**. Va servito entro **8 secondi**, altrimenti se ne va e Giorgia perde 15 di pazienza. Anche lui porta un malus a caso:
  - *Chiama tutto il quartiere*: clienti a raffica per 7 secondi
  - *Fa cambiare idea a tutti*: tutti i clienti cambiano ordine
  - *Chiede lo sconto*: −60 punti e combo azzerata
  - *Parla piano, Giorgia*: Giorgia serve a rilento per 8 secondi
  - Quando entra Giovanni urla «EEEEEEEHHHHHH»; se scade il tempo e se ne va esclama «MAAAAACCCCCOOOO» (fumetto, suono e voce del browser, se disponibile).
- Se Mariella non viene servita entro **5 secondi** grida «ZINGARAAAAA!» e tira un **calcio** a Giorgia: −10 pazienza, −50 punti e Giorgia è stordita per 1,5 secondi.
- A intervalli del tutto casuali Giorgia perde le staffe e dice: «MA COME SI PERMETTE?» (fumetto, suono e voce del browser, se disponibile).
- Ogni turno dura **90 secondi**. Il record è salvato nel browser (`localStorage`).

## Cliente speciale

Ogni tanto entra **CICCIOLEOTTA** (testa pelata, barba nera, baffi sottili, occhiali neri tondi, felpa panna con cappuccio, jeans larghi, scarpe bianche). Ordina come un cliente normale ma ha un po' più pazienza: servilo per ottenere +60 punti e +3 di pazienza, altrimenti se ne va (−12). Quando entra urla «CCCCCCCIAOOOOOOO». Non porta malus.

## Il benzinaio

Ogni tanto arriva **CICCIOCOPPOLA**, il benzinaio (tuta grigia da lavoro, capelli neri a spazzola). Non è un cliente: vuole che Giorgia gli **cambi i soldi**. Quando entra urla a caso «PEZZIMMEDDA» oppure «FIGGHISUKAMINCHI». Per servirlo tocca lui (o il pulsante **CAMBIO SOLDI** sullo scaffale) entro 10 secondi: +90 punti e +3 pazienza. Se aspetti troppo si arrabbia e Giorgia perde 12 di pazienza. Non porta malus.

## Il minorenne

Ogni tanto arriva un **MINORENNE** (maglietta arancione, cappellino rosso) che chiede le sigarette. **Non va servito**: Giorgia deve premere il pulsante rosso **CACCIA VIA** entro **8 secondi** (+100 punti e +3 pazienza).
- Se la scadenza passa, compare la scritta enorme **RESPONSIBLE**, parte la sirena e arrivano due **Carabinieri** che per 4 secondi fanno crollare la pazienza di Giorgia (circa −24).
- Se Giorgia gli vende le sigarette, l'effetto è lo stesso, con in più −100 punti.
- Premere CACCIA VIA quando non c'è nessun minorenne costa −10 punti e la combo.

## Turni

Se Giorgia supera il turno (pazienza sopra zero allo scadere dei 90 secondi) inizia il turno successivo: punteggio mantenuto, un po' di pazienza recuperata, clienti più numerosi e più veloci, ordini con più prodotti (fino a 4). Se la pazienza arriva a zero si riparte dal turno 1.

| Turno | Mariella può chiedere anche | Giovanni può chiedere anche |
|-------|-----------------------|-----------------------|
| 1 | solo CRUCIJOLLY | solo NPACHETTISIGARETTI |
| 2 | FAI SCOPA | GOMMICHIDDIBBLU |
| 3 | MILIADDARIO | TANNICCHIAISESS |
| 4 | VENTIPPPER | NCAFEEE |
| 5 e oltre | fino a 2 prodotti base in più | fino a 2 prodotti base in più |

Il numero di prodotti **varia a ogni cliente**: i clienti normali chiedono da 1 fino a 4 prodotti (dal turno 2 in poi), Mariella e Giovanni chiedono sempre il loro prodotto di base più un numero casuale di extra tra quelli sbloccati. La prima volta che compaiono in un nuovo turno chiedono di sicuro l'ultimo prodotto sbloccato. Lo scaffale arriva a 14 prodotti. Giovanni resta a 8 secondi.

## Su telefono

Il gioco è pensato anche per il touch: in verticale mostra 3 posti alla cassa, scaffale a 4 colonne con pulsanti grandi, e in orizzontale tutto in una schermata. Quando arrivano Mariella o Giovanni non compaiono messaggi di malus a schermo: restano solo l'effetto, il cartellino con il conto alla rovescia e l'etichetta del malus attivo sotto la scena. Sui telefoni che lo supportano c'è anche una breve vibrazione.

## Statistiche di fine turno

Alla fine di ogni turno (e a fine partita) compaiono le statistiche: punti del turno, clienti serviti e persi, combo massimo, pazienza finale, prodotto più venduto, Mariella e Giovanni serviti, minorenni cacciati, rapine evitate o subite, malus, errori alla cassa e totali di partita.

## Pinocchio e Alessio

Sotto la pazienza c'è la **barra PINOCCHIO**: si riempie col passare del tempo (e a ogni cliente servito). Quando è piena Giorgia grida e compare la scritta enorme **PINOCCCCCCCCHIO**; dopo 2 secondi Giorgia sparisce e alla cassa arriva **ALESSIO** (alto e magro, camicia blu scuro, pantaloni neri eleganti, ciuffo triangolare). Dopo 30 secondi Giorgia rientra e gli dà il cambio.

## FLASH

Una volta per turno entra **FLASH** (capelli neri con il gel, orecchino tondo argento, giubbotto di pelle marrone, pantaloni bianchi) a velocità supersonica: scia, tagli d aria e onda d urto. All ingresso il tempo **rallenta** per 10 secondi: nel locale fluttuano a rallentatore prodotti e monete e FLASH non può essere servito. Passati i 10 secondi va servito entro un tempo limite, altrimenti se ne va (−15 pazienza).

## Il gabbiotto e i rapinatori

Giorgia lavora dentro un gabbiotto con porta. Quando cambia i soldi a CICCIOCOPPOLA la porta si **apre**: va richiusa a mano con il tasto **CHIUDI PORTA** (o toccando la porta). Ogni tanto entrano i **rapinatori**:

- porta chiusa: se ne vanno a mani vuote, compare **RESPONSIBLE** (+50 punti);
- porta aperta: compare **NONRESPONSIBLE**, rubano l'incasso del turno e la pazienza di Giorgia si dimezza.

## Santo e la schedina del Lotto

Una volta per turno, a sorpresa, entra **SANTO** (capelli grigi, maglione grigio, jeans blu) e pronuncia **3 numeri da 1 a 90**. Tutto si ferma, ma Giorgia ha solo **30 secondi** per digitarli sul **tablet** (tabella con i numeri da 1 a 90) e premere **STAMPA**. Esce una schedina arancione chiaro con cornice bianca e il titolo «10 e Lotto» con i numeri giocati. Se il tempo scade, Santo se ne va arrabbiato.

- giocata giusta: **+150** punti e +6 pazienza;
- numeri sbagliati o tempo scaduto: **−80** punti, Santo se ne va arrabbiato (−12 pazienza).

## Il televisore del Lotto

Sulla parete c'è un televisore che mostra la tabella di tutti e **90 i numeri** del Lotto. Ciclicamente estrae **20 numeri** (in giallo) e poi **15 numeri Extra** (in rosso), accendendoli uno alla volta. È solo scenografia e rallenta quando entra FLASH.

## Il minigioco CAMBIA BANCONOTE

Ogni tanto, una volta per turno, entra **ZU TURI** (coppola nera, baffi bianchi, gilet marrone). Appena entra grida «EHI, GIOGGINA!», tutto si ferma e si apre da solo la cassa, senza bisogno di toccarlo:

- il cliente entra con una banconota da **50 o 100 €** (disegnata sul modello di quelle dell'euro: colori e dimensioni dei tagli, stelle, finestra, ponte, banda olografica) e chiede il cambio con una di queste frasi, scelta a caso: «MI CANCI I SODDI PPA BINZINA?», «GIOGGINA, MI CANCI I SODDI», «PRINCIPESSA MI SCANCI I SODDI?», «MENOMATA AIUTITI CANCIMI I SODDI». Un fumetto mostra anche i tagli richiesti (per esempio 3 da 10 e 1 da 20);
- la banconota compare grande al centro: toccandola, una mano di Giorgia la afferra e la porta in cassa;
- dalla **cassa** (tagli da 5, 10, 20 e 50 €, con scorta limitata) si toccano le banconote da mettere sul **banco**; toccando una banconota sul banco si rimette a posto;
- si preme **CONSEGNA IL CAMBIO** entro **32 secondi**. Cambio giusto: **+150** più bonus velocità (moltiplicato dalla combo) e +3 pazienza; sbagliato o tempo scaduto: **−60** e il cliente se ne va arrabbiato (−12 pazienza).

Le banconote del gioco sono disegni stilizzati e portano la scritta «FAC-SIMILE · SOLO GIOCO».

## Musica

Sottofondo in stile platform (brano originale, incorporato nel file): parte con il turno e si ferma a fine turno. Il pulsante 🎵 in alto la accende o la spegne e il gioco ricorda la scelta. Quando entra FLASH la musica rallenta insieme al tempo.

### Il tasto CICLO

Ogni volta che serve correttamente **Mariella 3 volte** (il contatore resta tra un turno e l'altro e si vede sul tasto, «CICLO 2/3») si accende il tasto rosso **CICLO** (anche tasto **C** sulla tastiera). Premendolo il gioco si ferma e Giorgia Menomated diventa furiosa: trema, ha la faccia arrabbiata, grida quattro frasi e insulta ogni cliente con scritte che compaiono sopra di loro. Poi esplodono tutti i personaggi sullo schermo (clienti, ladri, carabinieri) e la barra della pazienza torna al massimo. Il tasto si ricarica dopo altri 3 Mariella.

### KILL BILL

Quando c'è **Alessio** alla cassa (dopo la barra Pinocchio) il tasto CICLO si trasforma in **🗡️ KILL BILL** (anche tasto **K**), con lo stesso contatore del CICLO: si attiva dopo 3 Mariella servite e, una volta usato, si azzera e va ricaricato con altre 3. Premendolo Alessio va su tutte le furie e insulta i clienti; poi esce dalla cassa con una katana, taglia a fette uno per uno clienti, ladri e carabinieri presenti (schizzi e pozze di sangue in stile cartoon, i personaggi si dividono in strisce che cadono) e torna al suo posto. La barra della pazienza torna al massimo.

### Volume e voci

Il pulsante **🎚️** nella barra in alto (e nella schermata iniziale) apre il pannello del volume: due slider, con tasti + e −, per la **musica** e per la **voce** dei personaggi (da 0 a 100, salvati sul dispositivo). Mentre parla un personaggio la musica si abbassa un po'. Il pulsante **🎵** accende e spegne la musica; in apertura c'è anche «Prova la musica» per controllare che suoni.

Le voci dei personaggi esistono in due versioni, selezionabili nel pannello del volume:

- **voce registrata** (predefinita su Android): 105 battute pre-registrate e incorporate nel gioco (frasi dei personaggi e numeri del Lotto da 1 a 90), generate con un sintetizzatore italiano aperto (Kokoro, licenza Apache 2.0). Funzionano anche dove il telefono non ha una voce italiana, per esempio nelle app che incorporano le pagine web;
- **voce del telefono** (predefinita su iPhone e computer): la sintesi vocale del dispositivo.

## Voce sintetica

Su **Android (Chrome)** serve la voce italiana di Google: Impostazioni → Gestione generale → Sintesi vocale → installa l'italiano. Tocca "Prova la voce" e alza il volume multimediale.


Le frasi urlate dai personaggi usano la sintesi vocale del browser (Web Speech API). Sull'iPhone la voce parte solo dopo un tocco dell'utente e serve una voce italiana installata (Impostazioni → Accessibilità → Contenuti letti → Voci → Italiano). Nella schermata iniziale c'è il pulsante «Prova la voce» che sblocca l'audio e verifica se la voce italiana c'è. Se non si sente nulla controlla il volume multimediale del telefono.

## Avvio in locale

Basta aprire `index.html` nel browser. Nessuna installazione.

```bash
git clone https://github.com/infolibrapierluca-art/TabacchiMenomated.git
cd TabacchiMenomated
open index.html   # su Linux: xdg-open index.html
```

## Pubblicarlo con GitHub Pages

1. Carica il repository su GitHub.
2. Vai in **Settings → Pages**.
3. In *Build and deployment* scegli **Deploy from a branch**, branch `main`, cartella `/ (root)`.
4. Dopo un minuto il gioco sarà online su `https://infolibrapierluca-art.github.io/TabacchiMenomated/`.

## Note tecniche

- Un unico file (circa 1,4 MB, di cui 1,2 di audio): grafica interamente in SVG inline, effetti sonori generati con Web Audio API, musica di sottofondo (brano originale) e voci registrate incorporate in MP3.
- I dati audio in base64 stanno in fondo al file, dopo lo script del gioco: la schermata iniziale è pronta prima che siano scaricati.
- L'unica risorsa esterna è il font Fredoka da Google Fonts; offline si usa un font di sistema.

## Licenza

MIT, vedi [LICENSE](LICENSE).
