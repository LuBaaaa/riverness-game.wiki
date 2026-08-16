# Riverness — Team Development Conventions
## Indice

- [Introduction](#introduction)
- [Core Principles](#core-principles)
- [Definition of Done](#definition-of-done)
- [Decision Log](#decision-log)
- [Programmers](#programmers)
- [Artists](#artists)
- [Sound Designers](#sound-designers)
- [Game Designers](#game-designers)
- [Writers](#writers)

### Introduction

Questo documento definisce tutte le **convenzioni** adottate durante lo sviluppo di **Riverness** . Lo scopo è mantenere il progetto ordinato, leggibile e facilmente scalabile, riducendo errori, conflitti e tempo speso nella manutenzione del codice e degli asset.

### Core Principles

Ogni decisione presa durante lo sviluppo dovrebbe rispettare i seguenti principi fondamentali.

La leggibilità è più importante dell'ottimizzazione prematura.

La coerenza del progetto è più importante delle preferenze personali.

Ogni file deve essere facilmente comprensibile da un nuovo membro del team.

Ogni sistema deve avere una sola responsabilità.

Prima di creare un nuovo sistema verificare che non ne esista già uno equivalente.

Ogni modifica deve migliorare il progetto senza introdurre regressioni.

### Definition of Done

Quando, per una determinata feature, tutti gli step qui sotto sono stati completati, si dice che è pronta.

codice completo

testato

senza errori

UI collegata

audio

VFX

documentazione aggiornata

### Decision Log

Ogni decisione che modifica in modo significativo il progetto deve essere registrata sul **decision log** sul discord del progetto con il **format indicato nel messaggio pinnato** .

Ogni voce deve contenere:

Data

Autore

Decisione

Motivazione

Impatto sul progetto

## Programmers

### Convention Rules for Programmers

#### General Rules

- utilizzare sempre Git

- non lavorare direttamente sul branch main

- creare commit piccoli e descrittivi

- evitare file duplicati

- mantenere il progetto compilabile dopo ogni commit

- documentare le nuove feature

**Vantaggi:** riduzione dei bug, cronologia Git pulita, rollback semplici e collaborazione più efficace tra i membri del team.

#### Folder Structure

Come organizzare le cartelle di Unity.

**Assets** │ ├── Art ├── Audio ├── Animations ├── Materials ├── Models ├── Prefabs ├── Scenes ├── Scripts ├── ScriptableObjects ├── UI ├── VFX ├── Settings ├── ThirdParty

**Vantaggi:** facilita la ricerca dei file, evita duplicati e mantiene il progetto ordinato anche con molti asset.

#### Naming Convention

Come rinominare tutti i tipi di asset.

Scripts

**PlayerController** MonsterDatabase BattleManager

Interfacce

**IDamageable** ISaveable

##### Scriptable Object

**SO_Monster** SO_Item SO_Move

Prefab

**PF_Player** PF_Merchant PF_BattleArena

##### Material

MAT_Stone

Texture

T_Player_Idle

Sprite

SPR_Goblin

Animazione

AN_Player_Run

Audio

**SFX_Attack** BGM_Battle

**Vantaggi:** rende immediatamente riconoscibile il tipo di asset, migliora la leggibilità del progetto e semplifica la ricerca.

#### Code Style

- PascalCase per le classi

- camelCase per le variabili

- private con SerializeField

- evitare variabili pubbliche

- commentare solo codice complesso

- massimo una responsabilità per classe

**Vantaggi:** codice più leggibile, facile da mantenere e coerente tra tutti i programmatori del team.

#### Scene Convention

Le scene in Unity vanno chiamate con:

- PascalCase per le classi

- Nomi descrittivi e semplici

- se si hanno nomi simili aggiungere numero a destra (01-99)

**Vantaggi:** permette di individuare rapidamente le scene, evita nomi ambigui e mantiene una struttura coerente.

#### Prefab Rules

- un prefab una responsabilità

- niente modifiche dirette ai prefab originali

- usare Variants quando possibile

**Vantaggi:** riduce gli errori dovuti a modifiche accidentali, facilita il riutilizzo dei prefab e migliora la manutenzione.

#### Scriptable Object Rules

Usare Scriptable Object per:

- mostri

- mosse

- oggetti

- equipment

- dialogue

- missioni

- Non usarli per dati runtime

**Vantaggi:** separa i dati dalla logica, facilita il bilanciamento del gioco e rende il codice più modulare.

#### Git Workflow

##### Branch

```text
main
develop
feature/*
bugfix/*
hotfix/*
```

##### Commit

```text
Add battle menu
Fix save loading
Refactor inventory
```

##### Don’t

```text
fix
update
test
asd
```

**Vantaggi:** cronologia ordinata, minori conflitti durante il merge e sviluppo parallelo più sicuro.

#### UI Rules

- stessa palette colori

- stessi font

- stessi padding

- stesse dimensioni bottoni

**Vantaggi:** mantiene un'identità grafica coerente e migliora l'esperienza utente.

#### Asset Rules

Per ogni asset:

- nome corretto

- pivot corretto

- compressione corretta

- import settings corrette

**Vantaggi:** riduce problemi di importazione, migliora le prestazioni e rende gli asset più facili da gestire.

#### Performance

- evitare Find()

- usare Object Pool

- usare Addressables

- evitare Update inutili

**Vantaggi:** riduce il consumo di memoria, migliora il frame rate e rende il progetto più scalabile.

#### Documentation

Ogni sistema deve avere almeno:

- description

- dipendenze

- stato

- autore

- data ultima modifica

**Vantaggi:** facilita il passaggio di consegne, velocizza l'inserimento di nuovi membri nel team e riduce la dipendenza da una singola persona.

#### Scene Convention (GameObject Naming)

Come nominare ed organizzare i GameObject all'interno della Gerarchia (Hierarchy) delle scene in Unity.

##### Naming Rules

- **PascalCase** per tutti i GameObject di gioco: Player, EnemySpawner, MainCamera

- **Prefissi specifici** per elementi strutturali/organizzativi:

   - --- CATEGORY --- per le cartelle logiche o divisori di gerarchia (Empty GameObject usati solo come contenitori)

   - [SYSTEM] o [MANAGERS] per i GameObject di controllo globale presenti in scena

   - UI_ per tutti gli elementi dell'interfaccia utente (es. UI_MainMenu, UI_HealthBar)

   - LIGHT_ per le sorgenti luminose (es. LIGHT_Directional, LIGHT_Point_Red)

   - CAM_ per le camere secondarie o virtuali (es. CAM_Cinemachine_Follow)

- **Nomi al singolare** tranne per i manager di gruppo o i contenitori (es. Spawner, ma Enemies se contiene più nemici).

- **Suffissi per numerazione dinamica o multipla** : usare due cifre _01, _02 per elementi ripetuti (es. Waypoint_01, Waypoint_02).

##### Hierarchy

Tutte le scene dovrebbero seguire questa struttura base di contenitori principali (--- CATEGORY ---):

**--- MANAGERS ---** ├── [GameManager] ├── [AudioManager] └── [InputManager] --- ENVIRONMENT --├── Terrain ├── StaticProps └── ModularBuildings

--- LIGHTING & CAMERAS --├── MainCamera ├── DirectionalLight └── PostProcessingVolume

**--- GAMEPLAY ---**

├── Player ├── Enemies │├── Goblin_01 │└── Goblin_02 └── InteractiveObjects

--- UI --├── Canvas_HUD │└── UI_HealthBar └── EventSystem

##### Practical Rules for Hierarchy

1. **Azzerare le Transform dei contenitori Parent** : Ogni Empty GameObject usato come cartella/contenitore deve avere Position (0,0,0), Rotation (0,0,0) e Scale (1,1,1) per evitare problemi di coordinate nei child.

2. **Nessun nome di default** : Rinominare sempre i GameObject appena creati (es. mai lasciare GameObject (1) o Cube).

3. **Disattivare la mesh/collocazione visiva dei Manager** : I GameObject di sistema non devono contenere MeshRenderer o componenti grafici inutili.

**Vantaggi:** Rende la gerarchia pulita e leggibile a prima vista, facilita la ricerca tramite la barra di ricerca di Unity e previene bug legati a Transform errate nei parent.

Artists

### Convention Rules for Artists

#### General Rules

- mantenere uno stile grafico coerente

- utilizzare sempre la palette ufficiale del progetto

- seguire il documento di Art Direction

- evitare modifiche agli asset già approvati senza confronto con il team

- esportare sempre la versione sorgente e quella destinata a Unity

**Vantaggi:** mantiene uno stile artistico uniforme e riduce il rischio di incoerenze visive.

#### Folder Structure

```text
Art/
├── Characters/
├── Creatures/
├── NPC/
├── Environment/
├── UI/
├── Icons/
├── Props/
└── Concepts/
```

**Vantaggi:** organizzazione chiara degli asset e ricerca più rapida.

#### Naming Convention

Sprites

**SPR_PlayerIdle** SPR_Creature001

User Interface

**UI_Button** UI_Inventory

Icons

**ICON_Chain** ICON_Item

Backgrounds

BG_Forest

Visual Effects

VFX_Fire

portraits

Portrait_Merchant

**Vantaggi:** gli asset risultano immediatamente identificabili e facilmente utilizzabili in Unity.

#### Export Rules

- PNG con trasparenza

- PSD/KRA conservati come file sorgente

- stessa risoluzione per asset della stessa categoria

- pivot coerente

- nessun bordo trasparente inutile

**Vantaggi:** riduce problemi di importazione e mantiene tutti gli asset compatibili tra loro.

#### Animation Rules

- stessa durata per animazioni simili

- stesso frame rate

- naming coerente

- pivot invariato

**Vantaggi:** facilita l'integrazione delle animazioni e riduce il lavoro di adattamento.

#### UI Rules

- usare i font ufficiali

- mantenere padding e margin coerenti

- seguire la palette colori
- utilizzare gli stessi raggi degli angoli e gli stessi bordi

**Vantaggi:** garantisce un'interfaccia omogenea e professionale.

## Sound Designers

### Convention Rules for Sound Designers

#### General Rules

- Utilizzare esclusivamente audio originale o con licenza compatibile.

- Mantenere un volume coerente tra tutti gli effetti sonori.

- Seguire il documento di Audio Direction.

- Consegnare sempre il file sorgente e quello esportato.

**Vantaggi:** audio uniforme, integrazione più semplice e minore tempo di revisione.

#### Folder Structure

```text
Audio/
├── Music/
├── SFX/
├── Voice/
├── Ambient/
└── UI/
```

**Vantaggi:** organizzazione chiara e ricerca rapida degli asset audio.

#### Naming Convention

OST

**BGM_MainMenu** BGM_Battle

##### Sound Effects

**SFX_Attack** SFX_Button SFX_Footstep

##### Voice

**VOICE_Merchant** VOICE_Jester

##### Ambience

AMB_Forest

**Vantaggi:** identificazione immediata dei file e minori errori durante l'implementazione.

#### Export Rules

- WAV per i file sorgente.

- OGG per le musiche importate in Unity.

- Stesso sample rate per file della stessa categoria.

- Evitare clipping e distorsioni.

**Vantaggi:** migliore qualità audio e minori problemi durante l'importazione.

## Game Designers

### Convention Rules for Game Designers

#### General Rules

- Ogni nuova meccanica deve essere documentata nel GDD.

- Nessuna modifica importante senza confronto con il team.

- Ogni modifica deve riportare motivazioni e impatto sulle altre meccaniche.

- Evitare feature creep.

**Vantaggi:** mantiene una visione chiara del progetto e riduce modifiche inutili.

#### Balancing Rules

- Bilanciare sempre utilizzando dati oggettivi.

- Testare ogni modifica.

- Evitare modifiche basate esclusivamente sulla percezione personale.

**Vantaggi:** gameplay più equilibrato e modifiche facilmente verificabili.

#### Documentation

Ogni nuova meccanica deve specificare:

- description

- obiettivo

- input del giocatore

- output

- dipendenze

- casi limite

**Vantaggi:** rende l'implementazione molto più semplice per i programmatori.

## Writers

### Convention Rules for Writers

#### General Rules

- Rispettare la lore ufficiale.

- Evitare contraddizioni narrative.

- Ogni nuovo personaggio deve essere documentato.

- Ogni modifica alla storia deve essere approvata.

**Vantaggi:** mantiene la coerenza narrativa del mondo di gioco.

#### Naming Convention

Utilizzare sempre gli stessi nomi per:

- personaggi

- luoghi

- fazioni

- oggetti

- divinità

- mostri

Mai utilizzare sinonimi nei documenti ufficiali.

**Vantaggi:** evita confusione tra documentazione, dialogue e implementazione.

#### Dialogue Rules

- dialogue leggibili.

- Evitare informazioni ripetute.

- Ogni dialogo deve avere uno scopo.

- Utilizzare il tono coerente con il personaggio.

**Vantaggi:** dialogue efficaci e semplici da localizzare.

#### Lore Rules

Ogni nuova informazione deve riportare:

- periodo storico

- fazioni coinvolte

- personaggi coinvolti

- fonti della conoscenza

- collegamenti con eventi già esistenti

**Vantaggi:** mantiene la lore coerente e facilita future espansioni e ci fa evitare buchi di trama.
