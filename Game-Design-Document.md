Welcome to the riverness-game wiki!
# Riverness — Game Design Document

Versione: 0.2 Ultimo aggiornamento: 10/08/2026 Autori: Giaki, LuBa

## Indice

- [1. Vision](#1-vision)
- [2. Core Pillars](#2-core-pillars)
- [3. World](#3-world)
- [4. Exploration](#4-exploration)
- [5. Progression](#5-progression)
- [6. Combat](#6-combat)
- [7. Monster Collection](#7-monster-collection)
- [8. Equipment](#8-equipment)
- [9. Systems](#9-systems)
- [10. Art Direction](#10-art-direction)
- [11. Audio Direction](#11-audio-direction)
- [12. Narrative](#12-narrative)
- [13. Roadmap](#13-roadmap)

## 1. Vision
### 1.1 Elevator Pitch

_“Riverness è un JRPG monster collector con un combattimento a turni dinamico e strategico. Il suo mondo fonde estetica dark fantasy, ambientazione gotica ed elementi alchemici in un universo decadente, lacerato dai conflitti tra fazioni religiose e dalla presenza di aberranti creature divine. Esplora un vasto mondo interconnesso, cattura e comanda potenti creature grazie alla tua Catchain, forma la tua squadra d'assalto, stringi Patti con le divinità e scegli con quali fazioni schierarti in un viaggio in cui ogni decisione ha un prezzo.”_

### 1.2 Genere

Monster Collection RPG con combattimento, elementi tattici e struttura di combattimento dinamica, ambientato in un dark fantasy medievale con innesti neo-goth. Ibrido tra la struttura di cattura/gestione squadra alla Pokémon e l'atmosfera cupa e la struttura di esplorazione open/interconnessa del genere souls-like.

### 1.3 Piattaforme Target

PC e Nintendo Switch 2.

Essendo un JRPG a turni è ottimale con console portatili (Switch 2, Steam Deck, ecc. )

### 1.4 Target Audience

La target audience non solo agli appassionati del genere monster collection, ma anche ai videogiocatori che rimangono incantati dalle ambientazioni cupe del genere souls-like e che non disdegnano il combattimento dei JRPG a turni.

### 1.5 Riferimenti / Ispirazioni

Riferimenti di gameplay citati nei materiali di progetto (fonte: Riverness_Tabella_GDD):

- Dark Souls Trilogy — struttura open map interconnessa, covenant/patti, fabbro, quest e stile dei possibili DLC

- Pokémon (serie) — cattura creature, debolezze elementali, party management, switch in combattimento

- Pokémon GO — meccanica di lancio/mira in prima persona per la cattura
- Fear & Hunger I & II — skill tree senza livelli, assenza di esperienza classica, ambientazione e mood
- Honkai: Star Rail — creature come personaggi con skill e ultimate/signature move
- Genshin Impact — sistema di evoluzione/ascensione dei creature
- Fate/Stay Night & Fate/Grand Order — skill/incantesimi di comando del Protagonista
- Baldur's Gate III — accampamento e compagni
- Expedition 33 — combattimento a turni dinamico e accampamento/compagni
- Persona (serie) — codex/compendio, sinergie con NPC in base al legame
- Final Fantasy — QTE, dinamiche di cattura e combattimento a turni
- The Legend of Zelda (serie) & Portal — arma iconica (catena), fast travel tramite portali
- Demon's Souls — OST e art direction
- Hollow Knight (serie) — animazioni disegnate, vibes “handmade”, achievements
- Cult Of The Lamb — visuale isometrica in terza persona, camera fissa, grafica disegnata
- Vermis by plastiboo — riferimento per l'identità visiva della UI e art direction
- Full Metal Alchemist — sistema di alchimia
- H. P. Lovecraft — Azathoth

- 1.6 Unique Selling Points

**Un monster collection game crudo e spietato:** Le creature non sono compagni di avventure: sono calamità di origine divina, tenute sotto controllo con la forza magica delle catene. L'interfaccia stessa lo sottolinea (rumori e movimenti delle creature rabbiose e che ispirano pericolo, catene che stringono i ritratti delle loro icone UI).

**Combattimento a turni dinamico:** Grazie alle skill del Protagonista, QTE della cattura e delle cinematiche di alcune skill/abilità dei creature sia alleati che nemici: il combattimento a turni è dinamico e richiede strategia.

**Verità nascoste in piena vista:** Alcuni NPC/Descrizioni/Dialoghi hanno la funzione del meta-narratore svelando la verità sul mondo di gioco

sotto forma di infantili filastrocche e indovinelli. Il giocatore può decifrare questi indovinelli e filastrocche per avanzare nella comprensione della trama.

**Sistema di quest a bivi morali:** Le storie degli NPC principali cambiano drasticamente il loro destino in base alle scelte del Protagonista e con esso anche i reward, la loro utilità nel campo base e in battaglia.

## 2. Core Pillars
I principi guida che orientano ogni decisione di design (fonte: Riverness_VDD, sez. 5).

### Pillar 1: Un sistema magico con basi alchemiche

Il sistema magico di Riverness si basa su un mix tra magia classica e alchimia/pseudo-scienza medievale.

Barra della magia: le skill delle creature consuma la barra delle magie mentre usare attacchi base la ricarica

Interazione tra Elementi: elementi come radiazioni magiche e relazioni tra elementi in base a specie di leggi fisichemagiche

Le Fasi della Trasmutazione: i rituali riguardanti i creature rappresentano le fasi della trasmutazione.

### Pillar 2: L’Inefficacia dell’Acciaio, la Forza della Magia

Le armi convenzionali sono inutili contro i creature e poco efficaci contro le mutazioni solo la magia o gli elementi puri sono efficaci. Gli abitanti del mondo per difendersi da queste creature devono fare affidamento quasi esclusivamente su magia o strumenti magici e sulle proprie bestie per aprirsi la strada.

### Pillar 3: Sopravvivenza nel Caos Anarchico

Esplorare territori dilaniati dalle guerre costanti tra culti richiede costante adattamento e la gestione strategica di quali risorse usare.

### Pillar 4: Il Peso del Risveglio

Ogni azione del Protagonista lo avvicina al dilemma finale: continuare il ciclo e vivere per sempre nell'illusione di un sogno, nonostante sia corrotto e distorto, o spezzare il sogno cancellando Riverness per risvegliare la Divinità sperando possa generare un mondo migliore.

## 3. World
### 3.1 Setting & Ambientazione

L’universo di Riverness è la materializzazione del sogno comatoso di Baku, entità divina primordiale, ultima sopravvissuta a una guerra cosmica e intrappolata in un coma eterno a causa di un danno cerebrale. Tutto ciò che esiste: creature, umani, le Sei Divinità, il Protagonista, l'intero universo. Viene dal parto onirico della mente danneggiata di Baku.

Oltre un secolo fa il mondo di Riverness era casa di vari imperi all'apice dello splendore tecnologico e alchemico. Una catastrofe segnò l’origine di una nuova era: la comparsa delle energie elementali, delle rispettive divinità e di aberranti creature elementali. Oggi il mondo è precipitato in un'anarchia teocratica: non esistono più re o regni. Il mondo è diviso in “regioni” collegate a una divinità/energia e territori di confine lasciati al caos, queste regioni e territori sono abitati da delle sette o fazioni fedeli a una divinità. Tutto quanto nel mondo ora è in funzione delle divinità, molto lontano dalla visione utopistica e libera della precedente era, oggi rigettata e marchiata come era oscura e blasfema.

### 3.2 Tono e Atmosfera

Dark, asciutto e privo di speranza. I dialoghi non concedono sollievo; il legame fra Protagonista e creature è esplicitamente coercitivo, mai amichevole. L'estetica è dark fantasy medievale con innesti neo-goth.

### 3.3 Radiazioni Elementali

|**Nome**|**Divinità**|**Descrizione**|**Effetti**|**Effetti**|
|---|---|---|---|---|
|**Radiazione**|**collegata**||**Positivi**|**Collaterali**|
|Vita|Carna|Energia collegata alla natura e alla materia organica (animale e vegetale, esclusa quella di origine entomologica ). Incarna il concetto di corpo in opposizione all’anima.|Aumento anomalo della longevità (non immortalità) ; aumento del vigore; resistenza a veleni e malattie; velocità della rigenerazion e aumentata|Proliferazio ne anomala di cellule nel corpo; trasformazio ne chimerica con caratteristi che animali e/o vegetali; perdita del senno a causa del dolore e dal cambiamento dovuto dalla trasformazio ne.|

|**Nome**|**Divinità**|**Descrizione**|**Effetti**|**Effetti**|
|---|---|---|---|---|
|**Radiazione**|**collegata**||**Positivi**|**Collaterali**|
|Entomo|Serket|Energia collegata a tutto ciò che riguarda artropodi e impurità (materia organica di origine entomologica e veleni). Incarna il concetto della vita aliena (in opposizione a quella animale e vegetale) e della proliferazio ne incontrollat|Forza fisica e resistenza degli insetti; ali, armi e veleni naturali; sensi aumentati; capacità di sopravvivenz a e rigenerazion e degli arti|   Perdita dell’individ ualità in favore del diventare parte del sistema a mente alveare; costrizione all’assoluta obbedienza verso la dea Serket|
|||a.|||
|Anima|Shinigami|Energia collegata all’anima e alla morte oltre che alla conoscenza. Incarna il concetto di spirito/anim a|Rigenerazion e del corpo tramite consumo di sangue; vita eterna tramite sacrifici umani; conoscenza magica; furtività aumentata| Perdita della propria umanità e collasso mentale in seguito all’allungam ento della vita; trasformazio ne in abomini non- morti|
|Umor|Gong Gong|Energia collegata ai liquidi, all'elettric ità e alla psiche delle menti|Incrementata resistenza agli elementi; Potenza magica aumentata;| Perdita della forma corporea e trasformazio ne in liquido; invasione|

|**Nome**|**Divinità**|**Descrizione**|**Effetti**|**Effetti**|
|---|---|---|---|---|
|**Radiazione**|**collegata**||**Positivi**|**Collaterali**|
|||senzienti. Incarna le emozioni negative delle creature senzienti rappresentan dole come un abisso marino.|poteri di manipolazion e mentale|della mente con emozioni negative e conseguente pazzia o depressione|
|Minerale|Cherubim|Energia collegata ad ogni forma di commercio, minerali e metalli. Rappresenta il concetto di scambio equivalente|Incremento della resistenza e della capacità di trasporto; corpo resistente agli attacchi fisici; coercizione del prossimo tramite onestà forzata|   Tramutazione in mostro di minerale; aumento dell’avidità ; perdita di empatia|
|Energia|Tonatiuh|Energia collegata alla potenza fisica, al fuoco e al sole. Rappresenta il concetto di vita come guerra perpetua.|Forza fisica e velocità di reazione sovrumane; resistenza al dolore; sangue infuocato| Perdita costante di intelligenza ; crescente attrazione per la violenza; crescita incontrollat a di massa muscolare che porta a dolore e perdita di senno|
|Kosmos|Baku|Energia pura che racchiude in|Poteri che trascendono causalità;|Coma eterno; cancellazion e dalla|

|**Nome**|**Divinità**|**Descrizione**|**Effetti**|**Effetti**|
|---|---|---|---|---|
|**Radiazione**|**collegata**||**Positivi**|**Collaterali**|
|||sé il potenziale per far materializza re qualsiasi idea. Il potere di una vera divinità, è collegato al concetto dell’onirico|avveramento o cancellazion e di qualsiasi cosa|realtà; Mutazione estrema della personalità e della percezione della realtà|

### 3.4 Geografia / Regio

Le regioni non sono ancora mappate nel dettaglio; il mondo è strutturato per “regioni” collegate a una divinità/energia (vedi 3.5), con territori di confine tra un'area di influenza e l'altra. Le “regioni” principali sono collegate da passaggi.

|**Nome Regione** **(placeholder)**|**Nome Zona** **(placeholder)**|**Culto associato**|**Descrizione**|
|---|---|---|---|
|Regione_Vita|Città alta|Culto della Grande Madre|Borgo medievale ispirato all’Italia, cupo ma non nel caos, molte chiese|
|Regione_Vita|Città bassa|Culto della Grande Madre|Parte più disagiata della Città, case piccole, ammassate e decadenti, disordine, crimine, povertà, malattia|
|Regione_Vita|Bosco dei caduti|Culto della Grande Madre|Bosco sacro, dove riposa il corpo fisico di Carna. Rigoglioso in maniera innaturale. Toni sul mistico e whimsical, ma rimane l’atmosfera dark|

3.5 Lore / Storia del Mondo

|**Nome Regione** **(placeholder)**|**Nome Zona** **(placeholder)**|**Culto associato**|**Descrizione**|
|---|---|---|---|
|Regione_Vita|Golfo di carne|Culto della Grande Madre|Versione opposta del bosco, lato buio del potere di carna. Crescite di materia organica incontrollate, creature aggressive|
|Regione_Vita|Rovine Oscure|Redivivi|Covo segreto dei Redivivi costruito sulle rovine di un antico regno di mare, si sono stanziati qui poiché temevano le Sorelle della Quiete|
|Regione_Entomo|Dune del Leiuros|Lo Sciame|immenso paesaggio desertico corrotto da materia organica di origine entomologica, ricolmo di sottopassaggi e tane sotterranee, il cuore dello Sciame e la sua Imperatrice si trovano da qualche parte là sotto.|
|Regione_Entomo|Oasi degli insetti|Lo Sciame|Oasi incontaminata casa di una bizzarra branca dello sciame, un ecosistema in perfetta armonia abitato da creature Entomo pacifiche.|

|**Nome Regione** **(placeholder)**|**Nome Zona** **(placeholder)**|**Culto associato**|**Descrizione**|
|---|---|---|---|
||||Location di uno dei frammenti di memoria di Baku.|
|Regione_Entomo|Costa sommersa|Psicomanti Abissali|Rovine sommerse adibite a base di ricerca da potenti Psicomanti Abissali, un evento trigger potrebbe far emergere il laboratorio|
|Regione_Energia|Foresta bruciata|Legione del Cuore Ardente|Ampia foresta, campo di battaglia tra guerrieri della legione, gli scontri incessanti da un secolo, hanno mutato fortemente il territorio, intere aree rase al suolo, barricate, corpi di guerrieri senza vita.|
|Regione_Energia|Picco Mortale|Legione del Cuore Ardente|Solo i guerrieri veterani scelti da Tonatiuh possono uscire dalla foresta e risalire il picco per continuare la battaglia con avversari più degni, si dice che il vincitore di questa guerra siederà di fianco alla divinità su un trono di fiamme.|

|**Nome Regione** **(placeholder)**|**Nome Zona** **(placeholder)**|**Culto associato**|**Descrizione**|
|---|---|---|---|
|Regione_Energia|Bosco incantato|Culto della Grande Madre|Meta di pellegrinaggio dei membri del Culto della Grande Madre, luogo strettamente collegato a Carna e pervaso da magia dell’elemento Vita, tecnicamente nella regione Energia ma isolato dal resto dei territori dalla catena montuosa che protegge il dominio di|
||||Tonatiuh.|
|Regione_Energia|Lido di cenere|Legione del Cuore Ardente|Lido deserto completamente formato da cenere e resti di vegetazione, armi e cadaveri di guerrieri bruciati. Pervasa da una leggera quantità di elemento Anima la notte si possono sentire il coro di battaglia dei guerrieri caduti|
|Regione_Anima|Capitale della Chiesa del Dolore|Chiesa del Dolore|Città principale della regione e centro del culto della Chiesa del Dolore, caratterizzata da strutturegotiche|

|**Nome Regione** **(placeholder)**|**Nome Zona** **(placeholder)**|**Culto associato**|**Descrizione**|
|---|---|---|---|
||||e colori spenti (cremisi e nero), gli abitanti sono neutri e spenti, abbracciano completamente morte e dolore.|
|Regione_Anima|Paludi del Dolore|Chiesa del Dolore|Zone paludose che si estendono fino alla costa, comprendono il Lago del Dolore, con le sue acque rosso sangue è un luogo di culto per la Chiesa.|
|Regione_Anima|Cimitero delle ossa|Chiesa del Dolore|Cimitero sotterraneo della Chiesa, utilizzato per portare i morti all’oltretomba in sicurezza.|
|Regione_Anima|Monastero della Quiete|Sorelle dell Quiete|Monastero, oramai abbandonato, dimora delle Sorelle della Quiete, una branca che si è separata dalla Chiesa del Dolore, piuttosto che alla morte si dedica completamente al dio Shinigami. Nemiche dei Redivivi che secondo loro sfruttano la bontà di Shinigami.|
|Regione_Anima|Città fantasma|Lo Sciame|Un tempo città popolata dai membri della|

|**Nome Regione** **(placeholder)**|**Nome Zona** **(placeholder)**|**Culto associato**|**Descrizione**|
|---|---|---|---|
||||Chiesa del Dolore, situata ai piedi delle catene montuose dalla parte delle regioni desertiche, luogo adibito al riposo e alla contemplazione, è rimasta abbandonata da molto tempo, da quando Serket e i suoi insetti si sono stabiliti nel deserto vicino. Ora è dimora di insetti |
||||territoriali.|
|Regione_Umor|Moniliti dimenticati|-|Misteriosi monoliti disposti in forme concentriche il cui scopo non è mai stato compreso nonostante gli studi. L’atmosfera da la sensazione di essere in un punto dove lo spazio e il tempo perdono di significato, raggiungibile solo dopo un lungo percorso attraverso il continente (rif: Dark Souls I: lago di cenere).|

|**Nome Regione** **(placeholder)**|**Nome Zona** **(placeholder)**|**Culto associato**|**Descrizione**|
|---|---|---|---|
||||Location di uno dei frammenti di memoria di Baku.|
|Regione_Umor|Picchi ghiacciati|Psicomanti Abissali|Landa di terra situata su un’isola poco distante dalle coste del continente. Landa ghiacciata e inospitale, carica di elettricità statica e di tempeste. Comprende il Lago Tempesta un vasto lago ghiacciato sulla cui superficie passano venti ghiacciati ed elettrostatici che vanno a oltre 100km/h.|
|Regione_Umor|Arcipelago solitario|Psicomanti Abissali|Rifugio privato di Gong Gong e rappresentazione della sua natura di puro odio e invidia nei confronti delle altre forme di vita. Arcipelago di isole che fluttuano a causa dell’energia statica che satura l’aria.|
|Regione_Umor|Costa del riposo|Psicomanti Abissali|Costa gelida ma tranquilla, unico luogo risparmiato da venti carichi di elettricità.|

|**Nome Regione** **(placeholder)**|**Nome Zona** **(placeholder)**|**Culto associato**|**Descrizione**|
|---|---|---|---|
|Regione_Kosmos|Altopiano di Siderite|-|Terra di nessuno,non adatta alla vita organica, un altopiano gigantesco al centro del continente formato perlopiù da ferro e metalli di origine meteorica, a causa della peculiare composizione del terreno gli studiosi dell’era precedente alle divinità attribuivano al luogo poteri legati al cosmo.|
||||Location di uno dei frammenti di memoria di Baku.|

### 3.5 Lore / Storia del Mondo

#### L'Evento Principale

Un evento sconosciuto sconvolse il mondo, dando origine alle Sette Energie Divine. Come un raggio di luce bianca che attraversa un prisma e si scompone nei suoi colori, un'unica forza primordiale si frammentò in sette energie distinte, ciascuna legata a una diversa divinità. L'esposizione eccessiva e prolungata a queste energie provoca profonde mutazioni negli esseri viventi, trasformandoli in abomini.

Nello stesso momento apparvero anche le sette divinità, reclamando il mondo come proprio dominio. Nel giro di pochi decenni l'umanità cessò di occupare il vertice della catena alimentare. Con il crollo della civiltà avanzata ebbe inizio una nuova era. La storia precedente all'avvento delle divinità venne completamente cancellata, sia a causa delle guerre e del caos che seguirono

l'Evento, sia per la propaganda delle nuove fazioni religiose, che diffusero la convinzione che le divinità fossero sempre esistite e che il mondo fosse nato sotto il loro dominio.

Le conoscenze e le tecnologie delle antiche civiltà andarono perdute o furono cancellate. L'unica eccezione fu rappresentata dagli artefatti noti come Catchains, un'eredità dell'Impero X, l'ultima grande potenza a cadere dopo l'avvento delle divinità.

Sviluppate dagli Arcimaghi imperiali come estrema risorsa contro le creature, le Catchains sono catene infuse di magia capaci di piegare la volontà delle creature nate dalle Energie Divine. Furono l'ultimo, disperato tentativo dell'umanità di contrastare un mondo ormai irriconoscibile.

Con il passare dei secoli il loro scopo cambiò. Nate come strumenti di sopravvivenza, le Catchains divennero il simbolo di uno specifico gruppo di persone: mercenari, avventurieri, banditi e fuorilegge che catturano e sfruttano le creature per denaro, prestigio o ambizione personale.

La verità nascosta

L'intero universo di Riverness esiste all'interno del sogno di Baku, un'antica entità cosmica, ultima superstite della propria specie. Gravemente ferito durante una guerra combattuta tra esseri della sua stessa natura, Baku è precipitato in un sonno eterno dal quale il mondo stesso ha preso forma.

Le sette divinità non sono vere divinità.

Sono anomalie generate all'interno del sogno di Baku: manifestazioni nate da una corruzione della realtà onirica. Le Sette Energie Divine sono il riflesso materiale di questa anomalia e stanno lentamente destabilizzando l'intero sogno.

Se nulla verrà fermato, il sogno collasserà, trascinando con sé l'intera esistenza di Riverness.

#### L'incipit della nostra storia

Il Protagonista è un mago alchimista specializzato nello studio e nella cattura delle creature divine, si guadagna da vivere cacciando e contrabbandando creature.

RESTO DA DECIDERE

#### La scelta finale

Nel corso dell'avventura il Protagonista affronta i Campioni delle sei divinità, stringe patti con esse e ricompone gradualmente i frammenti della verità nascosta dietro Riverness.

Dopo la battaglia finale contro la mente di Baku che si è accorto dell’errore e cerca di ripristinare Riverness, il Protagonista preso coscienza della realtà delle cose dovrà affrontare una decisione.

- **Finale A** “lascia intatto il sogno” — Conclusa la battaglia finale, il Protagonista decide di lasciare tutto com’è, la minaccia viene debellata e il sogno continua.

-

- ● **Finale B “** spezza il sogno **”** Conclusa la battaglia finale, il Protagonista decide di porre fine al sogno. La realtà viene distorta,tutto inizia a svanire nel vuoto cosmico, come un buco nero tutto viene attratto al centro del sogno per poi svanire.

- **Finale C** “memoria ripristinata” — In giro per il mondo esistono delle bizzarre creature oniriche molto rare (uniche del settimo elemento segreto: Kosmos), catturarle fa ottenere i frammenti della memoria di Baku (di lore le creature stesse sono i frammenti), catturarne almeno 3 sblocca questo finale. Dopo la battaglia si ha la possibilità di ancorare completamente il sogno, dirottando il potere della divinità inerme, rendendolo indipendente dal sogno del dio e liberandolo Baku dalle sue sofferenze.

### 3.6 Fazioni

#### Disclaimer sui Patti Divini

Le divinità possono essere raggiunte solo da individui dotati di una minima sintonia con la magia. Presso specifiche location, I Santuari (luoghi sacri, saturi della radiazione elementale appartenente a una determinata divinità) è possibile stipulare un Patto Divino. Attraverso il Patto, il contraente riceve parte del potere della divinità.

Stringere un Patto non implica automaticamente l'appartenenza alla fazione che prega quella divinità. Le fazioni rappresentano organizzazioni religiose, militari o culturali nate attorno al culto di una divinità, mentre il Patto è un legame diretto tra individuo e divinità.

Esistono tuttavia alcune eccezioni. Alcune divinità (come Serket), considerano il Patto una forma di totale appartenenza (ad esempio chi stringe un Patto con l'Imperatrice dello Sciame entra inevitabilmente a far parte dello Sciame stesso, perdendo

progressivamente la propria individualità).

Ogni essere vivente può mantenere un solo Patto Divino attivo. Stringere un nuovo Patto comporta la rottura del precedente, con conseguenze che dipendono dalla divinità coinvolta.

#### Il Culto della Grande Madre

Religione che riconosce Carna come la dea creatrice del genere umano e unica protettrice di esso in un mondo ostile, predicano amore e perdono per il prossimo e sono specializzati in magie curative e potenzianti. Vagano per il mondo in processione stabilendo chieseospedali mobili nelle quali predicano e curano dato che considerano ogni essere umano un figlio di Carna e ritengono sacro alleviarne le sofferenze. Intorno a questi santuari si innalzano spesso baraccopoli di malati e bisognosi.

Fazione che è più probabile incontrare a inizio gioco dal Protagonista, offrono cure gratuite e potenziamenti temporanei.

#### Lo Sciame

Ammasso di servitori personali di Serket, poveri stolti che hanno barattato la loro individualità in favore di promesse di potere e salvezza. Fazione più popolosa ed eterogenea, composta da umani, mutazioni e creature tutti connessi al sistema di mente ad alveare con Serket come “ape regina”. Non hanno valori comuni se non riverenza assoluta per l’Imperatrice dello Sciame. Gli umani che ne fanno parte ottengono poteri legati a veleni e capacità fisiche potenziate ma vengono “infettati” da Serket, chi si oppone alla sua volontà viene lentamente consumato dall'infezione fino a perdere ogni traccia della propria umanità, trasformandosi in una bestia insettoide priva di volontà e sotto il suo completo controllo.

Fazione nemica più incontrata dai player durante il gioco.

#### Le Sorelle della Quiete

Convento di suore erudite che studiano e archiviano conoscenza riguardo la cosmologia religiosa del mondo, venerano Shinigami, Il Sommo Collezionista, ogni nuova conoscenza raccolta amplia il suo dominio sulla realtà. Vivono in un remoto monastero ai confini del mondo conosciuto e tracciato nelle mappe, oltre a praticare digiuno e voto del silenzio si cimentano in rituali nel nome di Shinigami offrendo parti della loro anima in cambio dell’allungamento della vita per poter continuare il proprio compito, ma ciò spesso comporta il subire orribili mutazioni e col tempo la perdita della propria coscienza.

Ad oggi l'intero convento è stato sterminato dall'unica superstite e

alleata del Protagonista. Sono state le creatrici della maggior parte dei testi sacri sulle varie divinità e dei manuali su magia e rituali.

#### I Redivivi

Gruppo assetato di potere che rapisce persone di ogni tipo per sacrifici umani rituali per poter offrire anime a Shinigami ricavandone potere ed immortalità. fanno parte di questa setta persone di ogni tipo da nobili e reali corrotti a reietti della società con desideri di riscatto ciò che li accomuna sono una mancanza di umanità molto marcata e nessun senso di colpa. Orribilmente mutati ma mantengono la loro coscienza si considerano al di sopra della razza umana.

Danno la caccia alla sorella della Quiete alleata del Protagonista dato che la considerano una “prescelta da Shinigami”, perciò vogliono offrirla in sacrificio al dio, poiché la considerano un sacrificio di suprema qualità.

Una delle fazioni che il Protagonista affronterà spesso in battaglia.

#### Gli Psicomanti Abissali

Gruppo d'élite  di maghi che traggono il loro potere dall'Abisso Insofferente, specializzati in magia di manipolazione della mente e magia di elemento Umor, soldati scelti da Gong Gong per i loro metodi logici e il disprezzo o amarezza nei confronti della vita, ma ancora più della vita disprezzano Tonatiuh e la sua legione di “mentecatti”. Entrare a far parte dell'élite è una scelta volontaria e comporta l'abbandono definitivo della propria carne mortale. Il corpo viene sostituito da una forma composta di acqua spiritica e coscienza, ottenendo immortalità e immunità ai danni fisici convenzionali. Essendo pochissimi, Gong Gong concede a ciascuno di loro una porzione considerevole del proprio potere, rendendoli tra gli individui più temibili del mondo.

Individui laconici e cupi, molto pericolosi e difficili da incontrare, è fortemente consigliato evitare lo scontro con gli Psicomanti Abissali.

#### La Gilda dei Mercanti

Ogni mercante, dal più rinomato commerciante di città al più losco venditore del mercato nero, entra a far parte della Gilda dei Mercanti per godere della protezione del Cristallo Scisso. In cambio di una parte dei propri ricavi e del rispetto delle regole della Gilda, i membri ricevono la benedizione della divinità, che rafforza il loro corpo e le loro difese, scoraggiando ladri, briganti e

chiunque tenti di sottrarre loro ciò che è stato ottenuto con uno scambio legittimo.

Per i membri della Gilda tutto ha un valore e ogni favore ha un prezzo: la generosità gratuita è vista con sospetto, mentre il commercio è considerato la forma più pura di equilibrio. Finché il tributo pattuito viene versato, Cherubim garantisce la loro protezione. Chi tenta di sottrarsi al pagamento perde immediatamente la benedizione e viene considerato debitore nei confronti della divinità.

Sebbene la Gilda mantenga una posizione ufficialmente neutrale nei conflitti tra le altre fazioni, il denaro e le risorse che controlla le conferiscono un'enorme influenza politica ed economica in tutto il continente.

#### La Legione del Cuore Ardente

Nonostante il nome, la Legione del Cuore Ardente non è un esercito organizzato, bensì una confraternita informale di guerrieri, duellanti, mercenari e attaccabrighe accomunati dalla devozione verso Tonatiuh, l'Astro di Sangue. Riconoscono in lui l'unica divinità degna di essere venerata definendo le altre: "divinità per codardi”, odiano particolarmente Gong Gong ed i suoi Psicomanti Abissali che chiamano “psico-cosi”, convinti che chi combatte protetto da un corpo immateriale non conosca il rischio né il vero valore della forza.

Violenti ma sinceri, impulsivi ma leali, i membri della Legione affrontano la vita come una continua prova di valore. Grazie al Patto con Tonatiuh possiedono forza e resistenza sovrumane e vagano per il mondo alla ricerca di avversari degni, battaglie memorabili e imprese da raccontare. Spesso decidono di aiutare nelle loro imprese chi si dimostra valoroso, anche senza conoscerlo, solo perché ne riconoscono il valore.

Un loro guerriero sarà un alleato fondamentale per il Protagonista, Non brillano per erudizione o strategia, ma pochi possono eguagliarli sul campo di battaglia.

#### I Trascendenti

Coloro che hanno compreso in parte o in tutto la natura del loro mondo senza venirne cancellati, conoscendo la verità possiedono abilità che plasmano la realtà e rompono le regole di gioco. Comprendere la vera natura della realtà significa entrare in conflitto con le leggi che la sostengono. Ogni utilizzo dei loro poteri aumenta il rischio di essere cancellati dall'esistenza, tutti

gli individui di questo tipo esistiti nel corso della storia del mondo si contano sulle dita d'una mano.

Un certo giullare, noto per scacciare creature con solo un mazzo di carte, potrebbe saperne qualcosa.

#### L’Ordine della Croce Ferrea

L'Ordine della Croce Ferrea è un esercito indipendente non affiliato ad alcuna divinità, mantiene l'ordine nelle città e negli insediamenti. Convinti che la giustizia debba prevalere anche in un mondo ormai corrotto, i suoi membri comprendono soldati, cavalieri e un ristretto numero di maghi addestrati al contrasto delle minacce umane, come criminali, culti estremisti e ribellioni, ricorrendo senza esitazione a prigionia, torture e pene capitali.

Pur disponendo di alcuni specialisti (vedi GDD Core Pillar n.3), l'Ordine non è specializzato ad affrontare creature, mutazioni e altre minacce soprannaturali.

L'Ordine non vieta i Patti Divini, ma li considera un male necessario. I suoi membri sono incoraggiati a fare affidamento esclusivamente sulla disciplina, sull'addestramento e sulla volontà umana. Coloro che stringono un Patto vengono osservati con sospetto e raramente ricoprono ruoli di comando. la loro invasione è malvista dalla maggior parte delle fazioni religiose, ma nessuna osa sfidare apertamente L'Ordine.

Il Protagonista potrebbe affrontarlo in battaglia o venire aiutato dall’Ordine in base alle azioni che compie.

Il Collegio Arcano

Il Collegio Arcano è l'istituzione accademica più prestigiosa del continente e la fazione più neutrale dal punto di vista politico e religioso. La sua missione è preservare, studiare e tramandare la conoscenza della magia. È inoltre una delle poche organizzazioni a custodire documenti riguardanti il mondo precedente all'avvento delle divinità. Forma maghi specializzati in numerose discipline che, una volta diplomati, prestano servizio presso regni, ordini e fazioni di ogni genere, contribuendo ad accrescere il prestigio del Collegio. I suoi Maestri seguono un principio fondamentale: "La magia appartiene al mondo, non agli dèi né ai regni."

Grazie alla propria neutralità, il Collegio gode del sostegno della maggior parte delle fazioni, che ne finanziano la ricerca e richiedono costantemente nuovi maghi. Fanno eccezione la Legione del

Cuore Ardente, che considera la neutralità Del Collegio da codardi, e Lo Sciame, con cui mantiene rapporti puramente pragmatici.

Il Protagonista potrà rivolgersi al Collegio per ottenere formazione, consulenze o servizi magici in cambio di denaro, ma alcune sue azioni potrebbero portarlo a entrare in conflitto con l'istituzione.

|**Radiazion** **e** **Elemental** **e**|**Peccato**|**Divinità**|**Personali** **tà**|**Effetto** **del Patto**|**Punizione**|**Fazione/i** **collegata** **/e**|
|---|---|---|---|---|---|---|
|VITA|Lussuria|Carna, la Grande Madre|Materna, altruista , amore ossessivo ; poteri legati al corpo e al sangue: dona | Eredità Vitale: HP e % di cura oggetti molto aumentati| Lore: nessuna, la Grande Madre perdona sempre Gameplay: nessuna|   Culto della Grande Madre|
||||vitalità||||
|ENTOMO|Superbia|Serket, l’Imperat rice dello Sciame|Egocentri ca, impazient e, ossessiva ; poteri legati a insetti e veleni: dona abilità velenose| Tossine Arcane: probabili tà su alcuni status aumentata , sblocca la “versione +” di alcuni status|   Lore: mutazione e trasforma zione in abominio insettoid e senza coscienza Gameplay: il Patto è irrevocab ile. Tentare di romperlo equivale a un game over, costringe ndo il|     Lo Sciame|

|**Radiazion** **e** **Elemental** **e**|**Peccato**|**Divinità**|**Personali** **tà**|**Effetto** **del Patto**|**Punizione**|**Fazione/i** **collegata** **/e**|
|---|---|---|---|---|---|---|
||||||giocatore a ricaricar e un salvatagg io precedent e, a meno che non si venga assolti.| |
|ANIMA|Gola|Shinigami , il Sommo Collezion ista|Silenzios o, goloso di anime, neutrale, poteri vampirici di assorbime nto dell’anim a: dona abilità vampirich e|       Velo Spettrale : dona effetto ruba-vita all’attac co base e alle skill, ma solo per HP persi nel turno precedent e|       Lore: si viene privati di parte della propria anima (quella nel contratto ), diminuend o la capacità di lanciare magie Gameplay: impossibi lità di usare le skill del Protagoni sta|   Sorelle della Quiete Spiriti Oscuri|
|UMOR|Invidia|Gong Gong, l'Abisso Insoffere nte|Arrogante , risentito , tormentat o dall'invi|Marea Impura: attacco magico enormemen te aumentato|Lore: le emozioni impure che potenzian o la magia|Psicomant i Abissali|

|**Radiazion** **e** **Elemental** **e**|**Peccato**|**Divinità**|**Personali** **tà**|**Effetto** **del Patto**|**Punizione**|**Fazione/i** **collegata** **/e**|
|---|---|---|---|---|---|---|
||||dia; eterno rivale di Tonatiuh, poteri legati ai fluidi e alle emozioni: dona conoscenz a|       , lieve probabili tà di subire confusion e dopo un attacco| spariscon o ma il danno alla psiche rimane Gameplay: debuff “Sediment i Abissali” : buona probabili tà di subire confusion e a inizio combattim ento,  il player viene “invaso” da Psicomant i Abissali (nemici extra)| |
|MINERALE|Avarizia|Cherubim, il Cristallo Scisso|Immobili e immuni allo scorrere del tempo, incarnazi oni dello scambio equivalen te, poteri legati ai|   Scambio Equivalen te: il Protagoni sta ottiene una abilità extra — Scambio Equivalen te: in cambio di| Lore: una penale, ai Cherubini non importa Gameplay: perdita della metà del denaro|     Gilda dei Mercanti|

|**Radiazion** **e** **Elemental** **e**|**Peccato**|**Divinità**|**Personali** **tà**|**Effetto** **del Patto**|**Punizione**|**Fazione/i** **collegata** **/e**|
|---|---|---|---|---|---|---|
||||tributi: donano qualsiasi cosa in cambio di un'offert a|denaro/og getti di valore si possono eseguire varie azioni|||
|ENERGIA|Ira|Tonatiuh, l'Astro di sangue|Violento, fiero, spietato; guida il Popolo del Sole in guerra eterna contro il rivale Gong Gong, poteri legati al fuoco e alla violenza fisica: dona forza|Spirito di Fuoco Puro: sblocca “ustione +”, se si è sotto effetto di ustione + 50% atk, lieve probabili tà di subire ustione dopo un attacco|   Lore: combustio ne spontanea , Tonatiuh è eccitato dalla tua ribellion e Gameplay: debuff “Giudizio di Tonatiuh" : buona probabili tà di subire ustione a inizio combattim ento, il player viene “invaso” dai soldati della legione (nemici extra)|       Legione del Cuore Ardente|
|KOSMOS|Nessuno|Baku, L’Univers|Cieco, danneggia|Non può essere|Lore: rimozione| Trascende nti|

|**Radiazion** **e** **Elemental** **e**|**Peccato**|**Divinità**|**Personali** **tà**|**Effetto** **del Patto**|**Punizione**|**Fazione/i** **collegata** **/e**|
|---|---|---|---|---|---|---|
|||o Comatoso|to e idiota, col suo sogno da vita all’unive rso intero, onnipoten te e vulnerabi le allo stesso momento: dona poteri legati al sonno| venerato apertamen te, venerarlo causa la rimozione dal sogno, ovvero la realtà|     dalla realtà Gameplay: si incorre in game over, costringe ndo il giocatore a ricaricar e un salvatagg io precedent e| |
|-|-|Nessuna|-|-|-|Ordine della Croce di Ferro Accademia di Magia|

## 4. Exploration
(fonte: Riverness_Tabella_GDD: categoria EXPLORATION)

### 4.1 Visuale e Camera

Visuale isometrica inclinata in terza persona, camera fissa che segue il player.

Esempi:

- Cult Of The Lamb

### 4.2 Struttura della Mappa

Pseudo-open map diviso in macro-aree tematiche interconnesse da dei passaggi, corridoi che uniscono le aree. Alcune aree saranno liberamente esplorabili in qualsiasi ordine all’inizio ognuna di difficoltà diversa, ma alcune aree saranno accessibili solamente dopo aver raggiunto un determinato punto nella trama. Le macro

Esempi:

- Dark Souls Trilogy

|**Regioni collegate**|**Nome Passaggio (placeholder)**|
|---|---|
|●Regione_Vita ●Regione_Entomo|Passaggio Sabbioso|
|●Regione_Vita ●Regione_Anima|Passaggio Verde|
|●Regione_Anima ●Regione_Entomo|Passaggio Rosso|
|●Regione_Anima ●Regione_Umor|Passaggio Nebbioso/Ghiacciato|
|●Regione_Anima ●Regione_Energia|Passaggio Roccioso|

### 4.3 Hub

Nessun hub principale, il giocatore può accamparsi in alcuni luoghi con funzione di checkpoint e parlare con i compagni.

Esempi:

- Dark Souls Trilogy: falò

- Baldur’s Gate III

- Expedition 33

### 4.4 Dungeon

Open map, qualche caverna e sotterraneo, nessun vero dungeon. principalmente aree di farming materiali per l'ascensione delle creature.

### 4.5 Aree di Influenza

Le macro-aree del mondo di gioco sono regioni tematiche sotto l'influenza di una delle divinità: il giocatore trova i loro templi e può unirsi al loro patto.

Esempi:

- Dark Souls Trilogy

### 4.6 Punti di Interesse

Tesori nascosti, NPC, mercanti e villaggi, sono tutti punti di interesse che appariranno nella minimappa di gioco.

### 4.7 Fast Travel

Il viaggio rapido si sblocca avanzando nella trama, verso mid-game insieme all’unlock delle aree late-game prima bloccate, consentendo al player di spostarsi tra i checkpoint già sbloccati nella mappa. Esempi:

- Dark Souls I

## 5. Progression
(fonte: Riverness_Tabella_GDD: categoria PROGRESSION)

### 5.1 Struttura della Progressione

Nessun sistema di livelli classico: la progressione avviene tramite skill tree, potenziamento, ascensione e rune per le creature e upgrade della catena per il player.

Esempi:

- Fear and Hunger I&II

### 5.2 Sistema di Esperienza

Non si guadagna esperienza: la progressione si basa esclusivamente sul loot ottenuto.

Esempi:

- Fear and Hunger I&II

### 5.3 Le Creature come Focus

Le Creature sono il fulcro del gameplay e della narrazione. Dal punto di vista del gameplay sono trattati più come personaggi (rispetto a, per esempio, Pokémon): con attacco base e skill/mosse proprie.

Esempi:

- Genshin Impact

- Honkai Star Rail

### 5.4 Potenziamento

Tramite il rituale di potenziamento (CITRINITAS), spendendo materiali rari, si purifica l’essenza delle creature che avranno una crescita delle statistiche. Citrinitas può essere eseguito più volte con costi sempre più elevati, questo può avvenire fino al completamento della purificazione della creatura. Ogni Citrinitas sbloccherà un pezzo dello skill tree della creatura.

Esempi:

- Genshin Impact

### 5.5 Ascensione

Al raggiungimento del limite di purezza di una creatura, verrà sbloccata la possibilità di eseguire il rituale dell’ascensione (RUBEDO) su di essa, che cambierà: aspetto, statistiche e inoltre sbloccherà un ulteriore perk dello skill tree.

Esempi:

- Genshin Impact

- Pokémon: evoluzione

### 5.6 Skill Tree

Lo skill tree delle creature ha una forma standardizzata in base all'elemento: tutti i perk sono sempre uguali per quel tipo, un perk sarà personalizzato in base alla creatura. Alcuni perk sono bloccati dal livello di purezza della creatura. Dopo l’ascensione lo skill tree viene aggiunto un altro perk (quello custom) allo skill tree.

Esempi:

- Fear and Hunger I&II

- Honkai: Star Rail

### 5.7 Il Protagonista

Il Protagonista ha un ruolo attivo nel gameplay: oltre a gestire il party di creature e le risorse, è Protagonista di QTE di cattura e tramite la catena utilizza skill magiche a supporto del party.

Esempi:

- Fate/Stay Night & Fate/Grand Order: incantesimi di comando

### 5.8 Patti

Attraverso il Patto, il contraente riceve parte del potere della divinità (es VITA -> HP e % di cura oggetti molto aumentati). Ogni essere vivente può mantenere un solo Patto Divino attivo. Stringere un nuovo Patto comporta la rottura del precedente, con conseguenze che dipendono dalla divinità coinvolta.

Esempi:

- Dark Souls Trilogy: patti

### 5.9 Endgame

“New Game+”, con aumento delle statistiche nemiche e del loot che si ottiene.

### 5.10 Curva di Difficoltà

Molta della difficoltà sarà legata all’elemento e al livello degli avversari, le IA dal mid-game in poi, avendo più oggetti e combinazioni elementali da usare, saranno più difficili da affrontare, culminando con una serie di boss-fight end-game e la battaglia finale.

## 6. Combat
(fonte: Riverness_Tabella_GDD: categoria COMBAT)

### 6.1 Tipo di Combattimento

Action turn-based: QTE di cattura e le skill del Protagonista danno dinamicità al combattimento a turni classico.

Esempi:

- Final Fantasy

### 6.2 Basi del Combattimento

Debolezze di elemento, status negativi, skill fisiche e magiche, cure, buff e debuff, oggetti e switch delle creature.

Esempi:

- Pokémon

### 6.3 Party e Switch

In combattimento è possibile scambiare uno delle 3 creature in prima linea con una delle 3 in panchina (party totale di 3:6 in campo, 3:6 in riserva). Durante alcuni eventi/quest, NPC alleati si uniscono in battaglia: in quei casi si arriva a 12 creature totali (6 player + 6 NPC), con 3 in campo (2 + 1 alleato) e 12 in riserva (4 + 5 alleato).

### 6.4 Attacchi e Skill

Ogni creatura ha un attacco base del proprio elemento principale e 4 skill di vari elementi, sia di base che sbloccabili tramite lo skill tree e swappabili liberamente.

Esempi:

- Expedition 33

Alcune creature, dopo l’ascensione, possiedono nello skill tree, mosse uniche con cutscene o signature move (rif. mosse Z di Pokémon

Esempi:

- Honkai: Star Rail: ultimate

- Pokemon Sole&Luna: mosse Z

### 6.5 Skill del Protagonista

Il Protagonista ha accesso a skill attive, da inserire nello slot skill della catena, queste skill sono di diverse tipologie: supporto, debuff, applicazione status o danno.

Esempi:

- Fate/Stay Night & Fate/Grand Order: incantesimi di comando

### 6.6 Tipologie di Scontro

- **Creature Divine selvatiche** — orde di creature, puoi: catturarne una,sconfiggerle o fuggire. Esempi:
- Pokémon
- Persona Series

- **Creature Divine di altri Portatori di Catena** — non possono essere catturati: si vince o si viene sconfitti, non si può fuggire. Esempi:
- Pokémon
- Persona Series

- **Altri nemici** — non possono essere catturate, sono trattate come creature speciali e non sono catturabili (di solito boss o mid-boss): si vince o si viene sconfitti, non si può fuggire. Esempi:
- Fear and Hunger I&II

### 6.7 AI

AI semplice ma non ripetitiva: valuta nel codice l'azione migliore da eseguire, quando possiede buone opzioni risulta difficile da sconfiggere.

Esempi:

- Pokémon

### 6.8 Vittoria e Sconfitta

Vincere qualunque tipo di battaglia garantisce loot utile. La sconfitta di una creatura del player è pensata per essere una perdita significativa: la creatura sconfitta occupare lo slot catena e gli oggetti per rianimarla sono rari; mentre un eventuale riciclo e re-summon (NIGREDO e ALBEDO-2), fa perdere la progressione nello skill tree della creatura.

Esempi:

- Pokémon: Nuzlocke

La sconfitta del player mostra una death screen classica, con caricamento dall'ultimo salvataggio.

## 7. Monster Collection
(fonte: Riverness_Tabella_GDD: categoria MONSTER COLLECTION + Visual DDC, sez. 3 e Personaggi/World Building)

### 7.1 Concept Generale

Un 'Pokémon-like' crudo e spietato: le creature non sono compagni affettuosi, ma armi feroci tenute sotto controllo con la forza magica delle catene.

### 7.2 Cattura — Le Catchains

Le Catchains sono catene magiche capaci di catturare creature condensandole in gemme elementali, richiedendo energia vitale dell'utilizzatore. Hanno un massimo di 6 creature dominate e lasciano cicatrici sul braccio del Cacciatore. Può essere  upgradata da un fabbro, potenziando passive e statistiche. Ogni catena ha 6 incavi per gemme, uno per ogni creatura (gemme colorate in base al tipo/elemento della creatura).

### 7.3 Sequenza di Cattura

- Indebolire la creatura — colpirlo con status o portarlo a bassa vita aumenta la probabilità di cattura.

- Marchio della creatura con simboli del rituale di cattura

- (In prima persona) scena della catena magica che appare dal cerchio rituale e stritola la creatura.

- QTE di cattura: aumenta la probabilità; fallire il QTE invece la abbassa drasticamente.

- Fallimento — la creatura si libera per sfortuna, scarsa abilità nel QTE o perché non indebolita a sufficienza: fugge, oppure (in alcuni casi) esegue un contrattacco che danneggia tutte le creature in campo.

- Successo — scena dinamica in cui la creatura viene soggiogata dalla catena; il gioco chiede se avviare il rituale della sublimazione (ALBEDO): se sì, la creatura diventa una gemma da incastonare sulla catena; se no, la creatura si libera e torna in battaglia.

- Successo con incavi al massimo — se si cattura una creatura ma non ci sono incavi liberi, si può eseguire subito il rituale della putrefazione (NIGREDO) (se sbloccato) altrimenti scartare la creatura.

### 7.4 Elementi

Le creature sono categorizzate secondo le sette Radiazioni/Energie Divine (vedi sez. 3.5 — VITA, ENTOMO, ANIMA, UMOR, MINERALE, ENERGIA, KOSMOS).

### 7.5 Ascensione

Vedi sez. 5.4 — rituale dell'ascensione (RUBEDO).

### 7.6 Gestione del Team e Re-summon

Party di 6 creature (3 active, 3 in riserva). Non è previsto un 'deposito' classico, bensì un sistema di riciclo e re-summon tramite il rituale della putrefazione (NIGREDO): riciclando una creatura si ottengono frammenti elementali necessari al rituale della resurrezione (re-summon); inoltre vengono restituiti una percentuale dei materiali usati per sbloccare lo skill tree, per il/i rituale/i di potenziamento (CITRINITAS) e per il rituale dell’ascensione (RUBEDO).

Esempi:

- Persona Series: Compendium

### 7.7 Codex

Il collezionismo non è il focus principale del gioco, ma deve comunque avere un peso per l'engagement: è previsto un codex con tutte le informazioni sulle creature, visibile che dia senso di completismo.

Esempi:

- Pokémon: Pokédex

### 7.8 Frammenti di Memoria di Baku

I frammenti di memoria di Baku, necessari all’unlock del **finale C** (vedi sez. 3.5: “La Scelta Finale”)

### 7.9 Bestiario

|**Nome**|**Tipo/Radiazione** **Rarità**|**Note**|
|---|---|---|

## 8. Equipment
(fonte: Riverness_Tabella_GDD: categoria EQUIP)

### 8.1 Catene Magiche

Arma principale del player — vedi sez. 7.2 per il funzionamento. La catena è una sola e va upgradata dal fabbro con materiali da forgiatura rari, la catena può avere varie skill di diverse categorie, le skill sono item chiave da inserire nello slot skill della catena.

#### Esempi
- Elden Ring: ceneri di guerra

### 8.2 Rune

Item ottenibili tramite: loot, drop in mappa e dai mercanti; possono essere impresse nelle creature per conferire loro bonus passivi (es. +10% danni bonus a mosse fisiche). Sono ottenibili in varie rarità (lo stesso tipo di runa può essere disponibile in varie rarità), equipaggiare le rune delle rarità più elevate richiede livello di purezza della creatura elevato e/o ascensione.

Esempi:

- BloodBorne: gemme del sangue

- Dark Souls Trilogy: anelli

### 8.3 Upgrade e Forgia

Un NPC specifico gestisce la forgia, ovvero Birdo, il quale ricopre in accampamento il ruolo di fabbro/artigiano. Il fabbro ci permette di potenziare le catene (migliorando statistiche e cooldown delle 'skill catena').

Esempi:

- Dark Souls Trilogy: fabbro

### 8.4 Patti — Vincoli ed Equipaggiamento Rituale

Infrangere le regole di un patto, o cambiarlo mentre lo si detiene, comporta penalità specifiche al patto stesso. Un NPC dedicato permette di uscire da un patto senza penalità e rimuovere i debuff associati, dietro pagamento.

#### Esempi
- Dark Souls Trilogy: Oswald di Carim, 'l'Assolutore'

### 8.5 Mercanti

In giro per il mondo di gioco si incontrano mercanti di vario tipo che vendono: rune, item e altro.

Esempi:

- The Legend of Zelda: BOTW

### 8.6 Altre Categorie di Equipaggiamento

Oltre a catena, skill catena, rune e patti; saranno presenti vari item pensati per la battaglia: oggetti curativi, oggetti annullastatus, oggetti di potenziamento, oggetti offensivi/infliggi-status e altri oggetti con usi specifici per la battaglia

### 8.7 Valute di Gioco

|**Type**|**Obtained**|**Usage**|**Details**|
|---|---|---|---|
|moneta comune|drop, battaglia, vendita, quest, ecc.| commercio, alcune interazioni|valuta comune, utility based, serve a comprare dai mercanti, sbloccare interazioni, ecc. **TBD:** usage anche in rituali, skill tree e upgrade catena|
|materiale skill tree|drop, battaglia, acquisto, quest, Nigredo|unlock dei perk dello skill tree|materiale non comune con varie rarità (e sprite che cambia) **TBD:** un tipo di materiale per elemento|
|materiale potenziamento|drop (non- comune), battaglia (bassa %), acquisto (limitato), quest, Nigredo|Rituale del potenziamento|materiale raro richiesto per il Rituale del potenziamento (costo maggiorato dopo ogni potenziamento)|

|**Type**|**Obtained**|**Usage**|**Details**|
|---|---|---|---|
|materiale ascensione|drop (raro), battaglia (bassissima %), quest| Rituale dell’ascensione|materiale molto raro, ottenibile in qta. limitate (rif. Dark Souls Trilogy: lastra di titanite), utilizzato dal Rituale dell’ascension (max. una volta per creatura) **TBD:** un tipo di materiale per elemento|
|minerale da forgia|drop (raro), acquisto (limitato), quest|upgrade della catena|materiale raro richiesto per l’upgrade della catena dal fabbro (costo maggiorato dopo ogni upgrade) (rif. Hollow Knight: minerale ferreo)|
|cristalli elementali instabili|drop (non- comune), acquisto (limitato), Nigredo|re-summon delle creature (Albedo-2)|materiale non comune, ottenuto dal Rituale della decomposizione e usato per re- summon delle creature **TBD:** materiale universale o un tipo per elemento, balancing re- summon delle creature|

## 9. Systems
(fonte: Riverness_Tabella_GDD: categoria SYSTEM; Riverness_TDD)

|**Sistema** Save System|**Dettagli** _Autosalvataggio e salvataggio manuale dal menu di_ _gioco, su file in formato JSON, collegato ai 3_ _Save Slot del Main Menu. (Stato implementazione:_ _vediTDD_ _sez. 4)_|
|---|---|
|Input|Supporto sia a mouse & keyboard sia a controller, tramite Input System ufficiale Unity con Action Map separate per Esplorazione, Menu e Battaglia, pilotate dallo stato di gioco (GameManager.CurrentState)._(Stato_ _implementazione: da iniziare)_|
|Localization|Doppiaggio in inglese, testo tradotto nelle lingueprincipali.|
|Dialogue|Poco parlato: doppiaggio riservato solo a linee di dialogo importanti o cutscene; per il resto box di testo classico.|
|Inventory|Inventario classico in stile JRPG.|
|UI|Parte fondamentale dell'identità visiva del gioco. HUD sempre presente (modalità disponibili: sempre on / assente / solo in combattimento — default: sempre on). Mostra HP e mana dei creature e barra di ricarica della 'skill catena'. Rif. estetico: 'Vermis' diplastiboo.|
|Animation|Animazioni disegnate, volutamente non troppo fluide per dare una sensazione artigianale (rif. Hollow Knight).|
|Camera|Fissa,segue ilplayer.|
|VFX|Effetti minimali, disegnati e potenziati con l'aiuto del 3D, per un effetto artigianale/old game(rif. Fear and Hunger I&II).|
|Achievement|Presenti: sconfitta boss, completamento codex, ottenimento di tutte le rune e catene, completamento di alcune quest, rigioco in modalità difficile/incubo, trofeo per speedrun — pensati per invogliare flexing e replayability (rif. From Software,Hollow Knight).|
|Scene Loading|Schermata di caricamento classica con barra di progresso e immagine/descrizione a schermo (rif. From Software). Caricamento gestito tramite SceneLoader centralizzato (coroutine, non bloccante)._(Stato: base funzionante — loading_ _screen/fade e Addressables ancora da implementare)_|
|Audio|Gestione centralizzata di musica(loop)ed|

|**Sistema**|**Dettagli**|
|---|---|
||effetti sonori (one-shot) tramite due AudioSource|
||dedicate, volumi regolabili separatamente.|
||_(Stato: base funzionante — in attesa degli asset_ _audio reali)_|

### 9.5 Accessibilità

[DA COMPILARE]

### 9.6 Multiplayer / Social

[DA COMPILARE]

## 10. Art Direction
(fonte: Riverness_VDD: sez. 1, 2; Riverness_Inspo_Assets)

### 10.1 Stile Visivo

Dark Fantasy Medievale con innesti moderni neo-goth: ferro, candele consumate, ambientazioni sacre e chiese strappate e tinte di nero. Nonostante la facciata classica e cupa, personaggi e ambienti — pur giocando molto sul contrasto col nero — presentano colori abbastanza accesi. Riferimenti di mood: bizzarro, inquietante, dark fantasy, gotico, colori saturi, contrasti forti.

"La realtà di Riverness ha delle crepe. A volte trovi una spada forgiata nel ferro antico, altre volte trovi dei cimeli non di questo luogo che nessun fabbro saprebbe come forgiare. Non farti domande. La mente del Grande Sognatore è un luogo bizzarro."

### 10.2 La Deformazione Sinaptica

Le aree geografiche del gioco riflettono i traumi di guerra di Baku. Avvicinandosi ai territori dei boss o ai confini del mondo, il visual inizia a 'glitchare' e frammentarsi: i fiumi sono vene, e l'acqua sangue.

### 10.3 UI Coercitiva

Niente menu puliti o amichevoli. Nella schermata di gestione squadra, i ritratti delle bestie sono avvolti da catene che si stringono; le creature ringhiano contro lo schermo.

### 10.4 Palette Colori

Base dark/nera con forti contrasti cromatici accesi (es. la fiamma magenta spettrale del candelabro di Daphne, il dorato del martello/guanti di Birdo, la luce arancione delle vene di Birdo simile a 'tubi al neon sottopressione').

### 10.5 Character Design

|**Personaggio**|**Design**|
|---|---|
|Dorian|Il Protagonista. Progenie magica, discendente dei pochi maghi sopravvissuti; usa le Catchains per domare le bestie a costo dellapropria carne.|
|Daphne Roasenda|High-Fashion Gothic spietato e affilato: abito da suora squarciato e tinto di nero, corsetto in vernice nera stringato, calze a rete strappate, stivali con tacco a spillo d'acciaio. Arma: candelabro sacro in metallo nero satinato con fiamma|

|**Personaggio**|**Design**|
|---|---|
||chimica color magenta spettrale.|
|Thorn|Contrasto tra onore cavalleresco medievale e decadimento industriale. Armatura a piastre intatta; una spalla con piastra di ferro spuntoni (scudo/arma), l'altra con mantello di velluto/seta verde. Il carapace/le falci da mantide dovute al patto con Serket hanno riflessi cangianti simili a vernice metallizzata o fibra di carbonio lucida.|
|Birdo|Gladiatore del sole: martello o guantoni di ferro dorato incisi coi nomi di moglie e figlia. Vene che pulsano di luce arancione intensa, simile a tubi al neon sottopressione sottopelle.|
|Giulio il Giullare|Re dell'anacronismo: costume asimmetrico, cinghie penzolanti, colletto di tessuto o mantella corta. Niente scarpe (consumate viaggiando), bende a coprire le vesciche. Le sue carte tarocco rispecchiano i tarocchi italiani, ognuna raffigura una creatura diverso di diversapotenza.|

### 10.6 Riferimenti Visivi / Moodboard

Creature (bizzarre, inquietanti, mutazioni)

- popodoodle — instagram.com/popodoodle

UI (intricata, medievale, sigillismo medievale)

- 'Vermis' di plastiboo

- jooacl_art (João Andrade) — ArtStation

Personaggi (bizzarri, inquietanti, mutazioni)

- FromSoftware — bacheca 'FromSoftware Character Design'

- jooacl_art (João Andrade) — ArtStation

Mondo (bizzarro, inquietante, mutazioni)

- Demon's Souls — bacheca 'Demon's Souls Aesthetic'

- Architettura gotica

- Architettura medievale italiana

## 11. Audio Direction
(fonte: Riverness_Tabella_GDD: riga Audio; Riverness_Assets_Inspo)

### 11.1 Stile Musicale Generale

Cupo, ma con vibe da old game (rif. OST di Fear and Hunger I&II e Demon's Souls).

### 11.2 Riferimenti per Contesto

Combat (dark, psichedelica, contrasto parte lenta / parte veloce)

- Jujutsu Kaisen OST — Looming Threat, Hurt, Extraordinary Emergency, Power of Special Grade Curse, Delirious, Eradicate, Self-Embodiment of Perfection, Special Grade Curse 'Smallpox Deity'

- Pokémon Black & White — Battle! Legendary Pokémon

Ambience (lenta, ansiogena, inquietante, oscura, misteriosa)

- Jujutsu Kaisen OST — The Source of the Curse, The Scariest, Cursed Womb Must Die, Geto's True Identity

- Lustmord — Purifying Fire

- Fear and Hunger I&II — intera OST

- Demon's Souls — intera OST

Cutscene (solenne, lenta, misteriosa, vibe storica)

- Jujutsu Kaisen OST — JUJUTSU KAISEN, The Night Parade of a Hundred Demons, Doom, The Words That Came From Deep Inside My Guts, Unguarded Moment

- Demon's Souls — intera OST

### 11.3 Sound Design

#### Filosofia generale

Il sound design di Riverness deve enfatizzare la natura ostile, decadente e soprannaturale del mondo. I suoni devono essere prevalentemente asciutti, materici e inquietanti, evitando un'impostazione eccessivamente cinematografica o spettacolare.

#### Ambienti

Gli ambienti devono possedere una propria identità sonora.

- `città → vento, legno, campane lontane, voci indistinte, attività degli abitanti`

- `chiese → riverbero, candele, passi sulla pietra, campane, sussurri`

- `foreste → vento, vegetazione, animali, rumori organici`

- `territori contaminati → suoni organici, pulsazioni, rumori umidi e innaturali`

- `territori delle divinità → soundscape specifico legato alla relativa Energia Divina`

- `luoghi sicuri → ambiente più silenzioso e meno opprimente`

#### Creature

Le creature devono essere distinguibili anche attraverso il suono.

Ogni creatura dovrebbe possedere:

- suono durante l'evocazione
- danno ricevuto
- KO

- cattura

Le creature non devono sembrare animali domestici o compagni amichevoli: il loro sound design deve comunicare **pericolo e mistero** .

#### Combat

Gli effetti sonori del combattimento devono rendere immediatamente percepibili:
- attacco
- impatto
- schivata/mancato colpo
- danno
- status
- buff/debuff
- KO
- cambio creatura
- cattura
- utilizzo di oggetti

- skill della Catchain

Caratterizzazione sonora differente in base all'elemento.

#### UI

La UI deve avere feedback sonoro per:

- selezione

- conferma
- annullamento
- apertura/chiusura menu
- cambio scheda

- errore
- acquisto

- ottenimento oggetto

- ottenimento creatura

- aggiornamento Codex

I suoni UI devono essere **discreti e coerenti con l'estetica medievale/occulta** , evitando suoni moderni da videogame generico.

#### Catchain e Cattura

La Catchain deve possedere una propria identità sonora ricorrente.
- Il giocatore dovrebbe riconoscere attraverso l'audio:
- preparazione della Catchain
- lancio

- impatto
- formazione delle catene
- resistenza della creatura
- successo
- fallimento

### 11.4 Voice Acting

Doppiaggio in inglese; testo tradotto nelle lingue principali (vedi sez. 9 — Localization). Riservato solo a linee di dialogo importanti o cutscene.

#### Elementi da doppiare:
- Dialoghi principali

- Prime linee di dialogo NPC secondari

- Dialogo/narrazione nelle cutscene

### 11.5 Musica Dinamica

#### Principi Generali

Durante il gioco avverranno dei cambi di musica con transizioni, per comunicare al player il cambio di mood o di contesto.

#### `Exploration → Combat`

Quando si passa dall’esplorazione a un combattimento: tramite incontro statico; dopo un dialogo di sfida con NPC nemico; ecc. l’audio/musica di ambiente passerà a quello di battaglia attraverso un SFX di transizione. Questo effetto ha il compito di interrompere bruscamente il precedente mood di gioco per fare spazio a quello nuovo.

- Volume più alto della media degli SFX

- Tono brusco che interrompa il mood precedente

- leggermente ansiogeno

#### Battle Escalation

Lo stato della battaglia può far mutare la musica dinamicamente tramite transizioni lisce, ad esempio:

- Battaglia normale `→ OST battaglia (senza modifiche)`

- Battaglia HP bassi `→ OST battaglia (più veloce e ansiogena)`
- Vittoria `→  VFX vittoria (speranzoso e tranquillo)`

- Sconfitta `→ VFX sconfitta (senza speranza e triste)`

#### Boss Battles

Boss e nemici d’Elite avranno OST diverse dal resto delle battaglie, due tipi di OST con varianti:

- Boss di trama

○ `divinità →` OST più cupa e pericolosa (OST con dettagli differenti per divinità)

- Nemici potenti `→  OST epica e frenetica (= per tutti)`

inoltre i Boss potrebbero avere:

```
Intro → Phase 1 → Phase 2 → Finale
```

#### Cattura

I suoni della cattura dovrebbero dare un senso di potere, all’inizio, e attesa prima di sapere l’esito della cattura.

- `Marchio del rituale di cattura → effetto magico`

- Evocazione delle catene `→ rumore di catene con sottofondo magico`

- `Costrizione del mostro →  rumore di catene che stringono materia viva`
- `QTE →` [Da decidere]

- `Successo →` [Da decidere]

- `Fallimento →` [Da decidere]

#### Final Battle

[Da decidere]

#### Transizioni Musicali

Effetti sonori o piccoli jingle che fanno da transizione per le musiche diverse, per transizioni tra le fasi di una boss music si possono usare sample di transizione tra le fasi e dividere le tracce in fasi:

1. Phase 1 (loop)

**2. Threshold cambio fase (deciso da codice)**

3. `Sample di transizione fase 1→2`

4. Phase 2 (loop)

5. Così via...

## 12. Narrative
(fonte: Riverness_Worldbuilding_Characters; Riverness_VDD)

### 12.1 Struttura della Storia

Narrazione ramificata: le quest dei compagni principali (Daphne, Thorn, Birdo) presentano bivi morali con esiti narrativi e meccanici diversi. La trama principale nasconde una verità che il giocatore deve ricostruire tramite indizi (in particolare tramite gli indovinelli di Giulio), fino al dilemma finale con più finali possibili.

### 12.2 Sinossi

Secoli dopo l’evento del prisma, Dorian, mago alchimista specializzato nell’utilizzo delle Catchains per la cattura e nell’addestramento delle creature divine generate dalle radiazioni delle Sei Divinità. Insieme a Daphne (non-morta eretica), Thorn (cavaliere vincolato a un patto d'amore forzato), Birdo (guerriero solare mosso da un'ira protettiva) e Giulio (l'unico ateo, portatore di una verità che non può dire apertamente), Dorian avanza verso il nucleo del mondo. Lì scopre che Riverness, le divinità e lui stesso non sono altro che il sogno febbrile di Baku, un'entità cosmica in coma eterno — e dovrà scegliere se preservare l'illusione o spezzarla per sempre.

12.3 Personaggi Principali

|**Nome**|**Ruolo**|**Descrizione**|
|---|---|---|
|Dorian|Protagonista / Cacciatore|mago alchimista principiante, usa le Catchains per catturare le creature divine.|
|Daphne Roasenda|Compagna — 'La Dama della Chiesa'|Non-morta resuscitata da Shinigami dopo aver ucciso le consorelle della sua Chiesa Gotica ormai mutate. Funge da stratega/informatrice: conosce i punti deboli delle mutazioni sacre e la teologia degli dei.|
|Thorn|Compagno — cavaliere vincolato a Serket|Veterano disilluso, sedotto dalla dea Serket con la falsa promessa di una protezione benevola. Sta mutando in un esoscheletro chitinoso. Cura il party in accampamento.|
|Birdo|Compagno — devoto di|Forza della natura ingenua e protettiva,mossa da un'Ira|

|**Nome**|**Ruolo**|**Descrizione**|
|---|---|---|
||Tonatiuh|istintiva contro chi minaccia il Protagonista o i deboli. Fabbro/artigiano in accampamento.|
|Giulio il Giullare|Compagno — meta- narratore, ateo|Unico a conoscere la verità sul sogno di Baku; non può rivelarla direttamente pena la cancellazione dall'esistenza. Evoca creature tramite tarocchi (più bassa la carta, più debole la creatura).|
|Baku|Antagonista ultimo / il Sognatore|Divinità Esterna sopravvissuta a una guerra cosmica, in coma eterno. Tutto Riverness è il suo sogno.|

### 12.4 Quest dei Compagni e Bivi Narrativi

#### Daphne Roasenda

Il suo cammino è un vicolo cieco psicologico: il senso di colpa per aver ucciso le sorelle la spinge verso la totale apatia.

**Via dell'Assoluzione (aiutarla a superare la perdita delle sorelle):** Accetta che l'uccisione sia stata un atto di pietà. Seppellisce i loro rosari; resta cinica ma più umana. Nel finale, se il mondo viene cancellato, svanisce con un sorriso, speranzosa di ricongiungersi con le consorelle.

**Via della Pietrificazione (spingerla verso la vendetta):** Il senso di colpa si indurisce; smette di parlare e la radiazione la consuma, diventando parzialmente incorporea. Nelle fasi finali chiede al Cacciatore di porre fine alla sua vita.

#### Thorn

**Via dell'Eretico (trovare un modo per farlo uscire dal controllo di Serket):** Spezza parzialmente il legame con Serket: non deve più adorarla ma la mutazione si blocca a metà; seguendo il suo rigido codice cavalleresco giura fedeltà al Protagonista. Dopo aver ucciso Serket con Thorn in accampamento, si scopre il destino di sua figlia.

**Il Prezzo della Superbia (spingerlo ad accettare Serket):** La sua volontà crolla; la mutazione insettoide giunge al culmine e si trasforma in un enorme abominio-insettoide corazzato privo senno. Il Protagonista può rinchiuderlo e tenerlo per pietà o porre fine alla sua sofferenza. Anche in questo caso, dopo aver ucciso Serket, si scopre il destino della figlia.

#### Birdo

**Via del Protettore (assecondare la sua natura gentile):** Mantiene la purezza; diventa il 'Campione Riluttante' di Tonatiuh, dimostrando che l'Ira può essere incanalata per difendere. Resta al fianco del Cacciatore fino alla fine.

**La Corruzione del Sole (costringerlo a compiere atti spietati):** La radiazione prende il sopravvento; perde ironia e gentilezza, diventando un guscio vuoto assetato di violenza cieca.

#### Giulio il Giullare

Fase Inizio Gioco: si esprime solo con filastrocche apparentemente prive di senso (indizi criptati sulla natura del sognatore). Fase Metà Gioco: se il giocatore unisce i punti, scopre che i suoi deliri descrivono la mappa del mondo vista dallo spazio profondo e i traumi della guerra cosmica. Fase Fine Gioco: quando il Protagonista pronuncia la parola chiave (il nome di Rem'Nath), Giulio smette di ridere e si unisce al gruppo per l'assalto finale.

### 12.5 Il Dilemma Finale

Nel corso dell'avventura il Protagonista affronta i Campioni delle sei divinità, stringe patti con esse e ricompone gradualmente i frammenti della verità nascosta dietro Riverness.

Dopo la battaglia finale contro la mente di Baku che si è accorto dell’errore e cerca di ripristinare Riverness, il Protagonista preso coscienza della realtà delle cose dovrà affrontare una decisione.

- **Finale A** “lascia intatto il sogno” — Conclusa la battaglia finale, il Protagonista decide di lasciare tutto com’è, la minaccia viene debellata e il sogno continua.

-

- ● **Finale B “** spezza il sogno **”** Conclusa la battaglia finale, il Protagonista decide di porre fine al sogno. La realtà viene distorta,tutto inizia a svanire nel vuoto cosmico, come un buco nero tutto viene attratto al centro del sogno per poi svanire.

- **Finale C** “memoria ripristinata” — In giro per il mondo esistono delle bizzarre creature oniriche molto rare (uniche del settimo elemento segreto: Kosmos), catturarle fa ottenere i frammenti della memoria di Baku (di lore le creature stesse sono i frammenti), catturarne almeno 3 sblocca questo finale. Dopo la battaglia si ha la possibilità di ancorare completamente il sogno, dirottando il potere della divinità inerme, rendendolo indipendente dal sogno del dio e liberandolo Baku dalle sue sofferenze.

### 12.6 Temi

- Coercizione e dominio mascherati da legame (il rapporto Cacciatore/creature, i patti con le divinità)

- Illusione contro realtà / il prezzo della verità (Baku, Giulio, il finale)

- Sacrificio e senso di colpa (Daphne)

- Fede tradita e seduzione del potere (Thorn)

- Innocenza e protezione in un mondo violento (Birdo)

- Anarchia teocratica e collasso dell'ordine sociale

### 12.7 Dialoghi e Sistema di Scelte

Dialoghi misti dipendenti da regioni, fazioni, e personaggi. Alcuni senza speranza, altri solenni e altri ancora infantili, il vocabolario difficile e antico (Rif.FromSoftware).

Il sistema di scelte sarà legato ai dialoghi con gli NPC principali che porteranno a bivi narrativi riguardanti finali delle quest.

## 13. Roadmap
##### ****Disclaimer!****

Questa sezione del documento è dedicata alla valutazione dei rischi che una determinata feature comporta: più è alto il rischio maggiore deve essere l’attenzione e il tempo dedicato alla determinata feature. Rendersi conto di aver “sbagliato” una feature e di doverle apportare delle modifiche a metà sviluppo, comporta una perdita di tempo e risorse imponente.

### 13.1 Milestone

|**Milestone**|**Contenuto**|**Data Target**|
|---|---|---|
|Vision Document|Elevator pitch, genere, target audience, USP — definizione della visione di alto livello del progetto.|Completato|
|GDD|Documento di design completo: world building, progression, combat, monster collection, equipment, systems, art/audio direction, narrative.|In corso|
|TDD|Documento tecnico: architettura dei Manager, sistemi core, convenzioni di implementazione.|In corso|
|Vertical Slice|Target per il Kickstarter: mappa esplorabile, 5 creature, 1 divinità interagibile (Carna), 2 NPC (giullare, merchant),sistemi| [DA DEFINIRE]|

||core funzionanti (cattura, battle, party, dialogo, save).||
|---|---|---|
|Alpha|[DA DEFINIRE — contenuti e sistemi previsti per questa fase]|[DA DEFINIRE]|
|Beta|[DA DEFINIRE — contenuti e sistemi previsti per questa fase]|[DA DEFINIRE]|
|Release|[DA DEFINIRE — scope del lancio]|[DA DEFINIRE]|

### 13.2 Team e Risorse

Game Designers:
- LuBa

|●Giaki|
|---|

Programmers:
- LuBa

Artists:
- Giaki.

Sound Designers:
- LuBa
- Giaki

Writers:
- LuBa
- Giaki

#### Risorse:
- Blender ● Unity ● FL Studio – Producer Edition ● Procreate

### 13.3 Rischi

|**Rischio**|**Impatto**|**Mitigazione**|
|---|---|---|
|Sistema Mostri (focus gameplay/narrat ivo)|I mostri sono il cuore di combattimento, cattura e progressione: un fallimento qui compromette l'interogioco.|Validare presto skill tree, attacco base e sinergie su un roster ridotto (le 5 creature della Vertical Slice) prima di scalare.|
|Visuale/Camera|Condiziona leggibilità di combattimento, esplorazione e lancio catena in prima persona; errori di setup si propagano ovunque.|Prototipare la camera in un ambiente di test dedicato e validare la leggibilità prima di produrre asset finali.|
|Skill Tree|Struttura condivisa da tutti i mostri (standardizzata per elemento): un difetto di design si replica su tutto il roster.|Validare la struttura standard su un solo elemento prima di replicarla sugli altri sei.|
|Catene Magiche|Arma principale del player e hub di quasi tutti i sistemi (cattura, equip, skill protagonista).|Sviluppare e testare le catene come sistema isolato prima di collegarle agli altri sistemi.|
|Lancio della Catena (1st person)|Combina Input, camera e catene magiche insieme: punto di massima complessità tecnica.|Prototipo standalone di mira/lancio prima dell'integrazione nel loop di cattura completo.|

|Basi del Combattimento|Fondamenta di debolezze elementali, status e switch: ogni altro sistema di combattimento ne dipende.|Implementare e bilanciare le basi con placeholder prima di aggiungere dinamicità/QTE.|
|---|---|---|
|Attacco Base e Skill dei Mostri|Ogni mostro richiede attacco base + 4 skill funzionanti e bilanciate: contenuto pesante daprodurre.|Definire un template dati (Scriptable Object) riutilizzabile per skill/attacco su tutte le creature.|
|Protagonista (QTE e skill catena)|Ruolo attivo del Cacciatore tocca sia combat che cattura; se poco reattivo, penalizza l'intera esperienza.|Playtestare presto il feel dei QTE con mockup prima di rifinire VFX/animazioni.|
|Action Turn- Based|Combina QTE cattura, skill protagonista e signature move: massima complessità di orchestrazione tra sistemi.|Integrare un sistema alla volta, partendo dal turn- based classico validato, poi aggiungere dinamicità.|
|Animazioni|Stile "disegnato, non troppo fluido" richiede lavoro artistico ripetuto per ogni entità; costo facile da sottostimare.|Definire un set minimo di animazioni (Idle/Attack/Hit/Death/Captu re) come standard per la Vertical Slice, poi espandere.|
