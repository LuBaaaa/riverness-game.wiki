# Riverness — Technical Design Document

Versione: 0.1

Ultimo aggiornamento: 07/08/2026 Autori: LuBa

## Indice

- [1. Introduzione](#1-introduzione)
- [2. Architettura Generale](#2-architettura-generale)
- [3. Sistemi Implementati](#3-sistemi-implementati)
- [4. Sistemi Da Implementare](#4-sistemi-da-implementare)
- [5. Decision Log Tecnico](#5-decision-log-tecnico)

#### ****Disclaimer!****

Questo è documento separato dal GDD, qui si documentano le decisioni architetturali e i sistemi di programmazione, non le meccaniche di gioco.

## 1. Introduzione

Questo documento raccoglie le decisioni tecniche e l'architettura software del progetto Riverness, separatamente dal Game Design Document. Va aggiornato ad ogni nuovo sistema implementato, seguendo lo stesso standard di documentazione già definito nelle Team Development Conventions: description, dipendenze, stato, autore, data.

**Obiettivo** : permettere a chiunque nel team (o un futuro collaboratore) di capire come funziona il codice e perché è stato costruito così, senza dover rileggere ogni riga sorgente.

## 2. Architettura Generale

Il progetto adotta un'architettura a Manager persistenti, inizializzati in un'unica scena Boot e mantenuti vivi per tutta la sessione tramite DontDestroyOnLoad(). Ogni Manager eredita da una classe base generica Singleton<T>, che centralizza la logica di istanza unica e persistenza.

- Nessun framework di Dependency Injection: valutato ma scartato per ora, overkill per una vertical slice.

- Nessun Service Locator: il Singleton diretto è stato preferito per leggibilità in fase di debug, a costo di un accoppiamento leggermente più rigido.

- Pattern riconsiderabile in futuro se il progetto scala oltre la vertical slice.

### 2.1 Flusso di avvio

- La scena Boot (build index 0) contiene i GameObject GameManager, SceneLoader, AudioManager.

- Ogni Manager si registra in Awake() (ereditato da Singleton<T>) e diventa persistente.

- Il GameManager, in Start(), richiede il caricamento della scena MainMenu tramite SceneLoader.

## 3. Sistemi Implementati

#### ****Disclaimer!****

Ogni sistema è documentato secondo lo standard: description, dipendenze, stato, autore, data.

### Singleton<T>

|**Description**|Classe base astratta e generica da cui ereditano tutti i Manager persistenti. Garantisce una sola istanza viva per tutta la sessione di gioco e centralizza la logica di DontDestroyOnLoad e controllo duplicati.|
|---|---|
|**Dipendenze**|Nessuna (pilastro del sistema di Manager)|
|**Stato**|Completo — pronto per l'uso da parte di nuovi Manager futuri|
|**Autore**|LuBa|
|**Data ultima** **modifica**|07/08/2026|

#### **Percorso:** Assets/Scripts/Core/Singleton.cs

### GameManager

|**Description**|Punto di ingresso centrale del gioco. Gestisce lo stato corrente (GameState: Boot, MainMenu, Exploration, Dialogue, Battle, Paused) e notifica i cambi di stato tramite evento C# (OnGameStateChanged).|
|---|---|
|**Dipendenze**|Singleton<T>, SceneLoader|
|**Stato**|Base funzionante — da estendere quando Input System e Battle System saranno implementati (uso di CurrentState per determinare Action Map attiva)|
|**Autore**|LuBa|
|**Data ultima** **modifica**|07/08/2026|

**Percorso:** Assets/Scripts/Managers/GameManager.cs

### SceneLoader

|**Description**|Unico punto autorizzato per il caricamento delle scene. Usa una coroutine con SceneManager.LoadSceneAsync per caricamento non bloccante.|
|---|---|
|**Dipendenze**|Singleton<T>|

|**Stato**|Base funzionante — da estendere con loading screen / fade e, in futuro, Addressables|
|---|---|
|**Autore**|LuBa|
|**Data ultima** **modifica**|07/08/2026|

#### **Percorso:** Assets/Scripts/Managers/SceneLoader.cs

### AudioManager
|**Description**|Gestione centralizzata di musica (loop) ed effetti sonori (one-shot) tramite due AudioSource dedicate, con volumi separati e regolabili.|
|---|---|
|**Dipendenze**|Singleton<T>|
|**Stato**|Base funzionante — in attesa degli asset audio reali (fase Sound Design)|
|**Autore**|LuBa|
|**Data ultima** **modifica**|07/08/2026|

#### **Percorso:** Assets/Scripts/Managers/AudioManager.cs

## 4. Sistemi Da Implementare

Prossimi sistemi in ordine di priorità, come da roadmap tecnica concordata:

### Save System

|**Description**|Salvataggio/caricamento dati di partita su file (formato JSON). Da collegare ai 3 Save Slot previsti nel Main Menu.|
|---|---|
|**Dipendenze**|GameManager|
|**Stato**|Da iniziare|
|**Autore**|—|
|**Data ultima** **modifica**|—|

### Event System (Event Channels)

|**Description**|Sistema di eventi disaccoppiato basato su ScriptableObject (pattern GameEvent), per sostituire gli eventi C# diretti dove serve disaccoppiare UI, Battle e Party.|
|---|---|
|**Dipendenze**|Nessuna diretta — sistema trasversale|
|**Stato**|Da iniziare|
|**Autore**|—|
|**Data ultima** **modifica**|—|

### Input System

|**Description**|Gestione input tramite pacchetto ufficiale Unity Input System, con Action Map separate per Esplorazione, Menu e Battaglia, pilotate da GameManager.CurrentState.|
|---|---|
|**Dipendenze**|GameManager|
|**Stato**|Da iniziare|
|**Autore**|—|
|**Data ultima** **modifica**|—|

## 5. Decision Log Tecnico

Estratto del Decision Log relativo alle scelte architetturali. Formato coerente con quello richiesto nelle Team Development Conventions.

|**Data**|**Autore**|**Decisione**|**Motivazione**|**Impatto**|
|---|---|---|---|---|
|07/08/20 26|LuBa|Adozione pattern Singleton<T> generico per i Manager, invece di Singleton scritti a mano o DI framework.| Compromesso tra struttura e semplicità per team di 2 programmatori su vertical slice; DI framework valutato ma considerato eccessivo per la scala attuale.| Tutti i Manager futuri erediteranno da Singleton<T> ; migrazione a DI possibile in futuro se il progetto scala.|
|07/08/20 26|LuBa|Architettura basata su scena Boot persistente per inizializzare i Manager.|     Evita di reinizializzare i Manager ad ogni cambio scena e centralizza il punto di ingresso del gioco.| Build Settings deve sempre includere Boot come prima scena (index 0).|

**Nota:** aggiungere una nuova riga a questa tabella ad ogni decisione architetturale significativa, mantenendo coerenza col Decision Log ufficiale su Discord.
