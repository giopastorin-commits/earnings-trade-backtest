# H2 V2.1 — Lotto prospettico 3

Data di fissazione: 2026-12-01 (Europe/Rome). Data di completamento: 2026-12-02 (Europe/Rome).

## Confini e codice

| Voce | Valore |
|---|---|
| Branch | `research/h2-v2-1-build-inputs` |
| Commit padre (sigillo lotto 2) | `091fae23fbf3eed082789fe9d629ad2fdfba99be` |
| Modifiche a codice, algoritmi, filtri o modello | Nessuna |
| Finestra `reference_session_date` | 2026-11-23–2026-11-30 |
| Ultima seduta XNYS completata al momento della fissazione del lotto | 2026-11-30 (calendario `exchange_calendars` 4.13.2 del codice: 2026-11-26 chiuso, 2026-11-27 mezza seduta con chiusura 18:00 UTC) |
| `price_target_session` | 2026-11-30 |
| `price_run_id` | `H2V21_PHASE1_BATCH3_20261201_A2` (vedi D-003) |
| Modello congelato SHA-256 | `16a74ac113444dc6cc4d2c27c4f01ad1dd1aa462232dc55303677f07a89db087` |
| Nuova stima del modello | No |
| Outcome PROSP caricati o calcolati | No |

Il lotto è stato eseguito con il codice invariato del commit padre e con `config/h2_v2_1_batch3.json`. I campi `expected_*` sono stati compilati nello stesso ordine del lotto 2: hash del modello alla creazione; hash d'insieme dei prezzi non rettificati e numero di ticker dopo la build; hash d'insieme dei prezzi rettificati dopo la loro acquisizione; hash dell'input dopo l'applicazione dello screen split; hash delle previsioni dopo la previsione.

## Snapshot sorgente

Gli orari provengono dai manifest; dove il manifest non registra la fine, la fonte è indicata.

| Fonte | Periodo acquisizione UTC | SHA-256 d'insieme | SHA-256 manifesto |
|---|---|---|---|
| SEC, cutoff fisso 2026-12-01 14:00:00 UTC | avvio 2026-12-01 14:00:00 UTC (`run_started_at_utc`); fine 15:03:32 UTC (ultima scrittura di `sec_acquisition_manifest.json`, il manifest non ha un campo di fine) | `1a903635241e0ab4913e5eefe5d12b4d577c344b7be4870692b0ad5804279fb3` | `c7d02178761ca8c9148c102d43232439c266717c0083a45702787fca2867dc27` |
| Twelve Data `time_series`, `adjust=none`, target 2026-11-30, richiesta fino al 2026-12-01 esclusivo, run A2 | 2026-12-02 09:13:16.992–10:28:40.074 UTC | `61b7fd83d8ebcb019355036061a07a12741e0cf58c7ad6a731078d60c3c90b85` | `642813631d873cd64fe235db574fb0fda61d10a8404840024ede952c9ef286ca` |
| Twelve Data `time_series`, `adjust=splits`, 103 ticker DEV/PROSP, stessi estremi | 2026-12-02 15:31:57.970803–15:46:16.200015 UTC | `464d0a922e67bc7296ee1efa4211aff8a74c735e06f215ab17d2d1012dbcdc6a` | `288d928039d722a16ca5098dd8045aa8471949d221232c56c77f1c75fd8430ed` |

Il cutoff SEC delle 09:00 UTC era già trascorso all'avvio; come previsto, è stata usata l'ora intera precedente all'avvio (14:00 UTC). L'acquisizione SEC è stata lanciata dal titolare in una finestra separata, perché lo User-Agent SEC del codice congelato contiene il suo indirizzo email.

I due snapshot Twelve Data sono nuovi, separati dagli snapshot dei lotti 1 e 2 e conservati localmente fuori dal repository in `C:\Users\giopa\h2-v2-1-phase1-private\batch3\`. Non sono state mescolate fonti.

Controlli sugli snapshot Twelve Data:

- Nessuna barra successiva al 2026-11-30 nei file grezzi, normalizzati e troncati di entrambi gli snapshot. Il codice congelato chiede `end_date` esclusivo e interrompe l'acquisizione se il fornitore restituisce una barra oltre il target (`normalize_response`).
- `adjust=none`: 518 emittenti, 515 `ACTIVE_COMPLETE` fino al 2026-11-30 e 3 `PROVIDER_FAILURE` (HTTP 400): `SKYD` (simbolo `PSKY`), `WBD`, `KVUE`. `SKYD` e `WBD` avevano lo stesso esito nel lotto 2. `KVUE` nel lotto 2 era `ACTIVE_MISSING_LATEST` con ultima barra il 2026-10-30; nel lotto 3 il fornitore risponde HTTP 400. `KVUE` non ha eventi DEV o PROSP_BATCH3 (riga di esclusione `OUTSIDE_SAMPLE_WINDOW`), quindi la differenza non tocca il lotto. SPY completo: 319 barre dal 2025-08-25 al 2026-11-30.
- `adjust=splits`: 103 ticker su 103 `ACTIVE_COMPLETE`, 103 risposte HTTP 200, un solo blocco di acquisizione con stato `COMPLETE`.
- Crediti Twelve Data del 2026-12-02 (piano 800 al giorno): 520 per `adjust=none`, 104 per `adjust=splits`, uso giornaliero finale 625. Il 2026-12-01 la run interrotta A1 ne aveva usati 309.

## Input e controllo split

| Conteggio | Valore |
|---|---:|
| Eventi candidati PROSP_BATCH3 | 14 |
| Ammissibili finali PROSP_BATCH3 | 14 |
| Esclusi PROSP_BATCH3, qualsiasi motivo | 0 |
| Esclusi `CORPORATE_ACTION_SPLIT` | 0 |
| Esclusi `SPLIT_CHECK_UNAVAILABLE` | 0 |
| Fattori di rettifica rilevati nell'universo controllato | 1 |
| Fattori che intersecano una finestra evento PROSP_BATCH3 | 0 |

I 14 eventi hanno seduta di riferimento 2026-11-23 (8), 2026-11-24 (5) e 2026-11-30 (1). Le esclusioni con campione `UNASSIGNED` (9, motivo `TIMING_INTRADAY`, comunicati dal 2026-10-13 al 2026-11-12) sono identiche a quelle del lotto 2 e cadono fuori dalla finestra del lotto.

Il fattore rilevato è `NFLX`, data 2025-11-17 (seduta precedente 2025-11-14), rapporto 10 (frazionamento 10 a 1). Il file dei fattori rilevati è identico a quello del lotto 2. La regola congelata è `price_window_start < detected_split_date <= reference_session_date`: `NFLX` ha un solo evento, in DEV, con riferimento 2026-10-20 e finestra dal 2026-07-27; non ha eventi PROSP_BATCH3, e le finestre del lotto 3 iniziano dal 2026-08-28. Il fattore resta quindi fuori da ogni intervallo.

L'input finale `h2_v2_1_inputs_prosp_batch3.csv` ha SHA-256 `a210bfae4d8fa84c3bd59b318173cde0a7429e2491663e2d5ff77ba8da6aba92`, identico all'output della build: lo screen split non ha rimosso eventi. La verifica split ha letto entrambe le serie soltanto fino alla seduta di riferimento pertinente, secondo il codice congelato.

La pipeline invariata produce anche una copia tecnica DEV nel proprio output di lavoro (`3f1ece2cb8d44fe0b5169fc0fbaf50fa7efda0682f16a238da13bb48e61e950f`, diversa da quella del lotto 2 perché ricostruita da snapshot nuovi). Non è un nuovo snapshot DEV, non sostituisce il file congelato D-001 e non viene incluso tra gli artefatti di consegna del lotto 3.

## Previsioni e sigillo

| Voce | Valore |
|---|---|
| Eventi con previsioni | 14 |
| Eventi non previsti | 0 |
| SHA-256 `h2_v2_1_predictions_batch3.csv` | `38ddb556769f5a6ec52882c75daf4460310645b249dc9b71e44eed710ff9bbf3` |
| `S_seal` | 2026-12-01 (vedi D-003) |
| D20 degli eventi del lotto | 2026-12-22, 2026-12-23, 2026-12-29 |
| Eventi del lotto con D20 ≤ `S_seal` | 0 |
| SHA-256 `H2_V2_1_SEAL_MANIFEST.json` dopo il blocco `prosp_batch3` | `82bfb6b5af7b849e6a705715e89a82c8815cb6bd692090f9fb43fa61d4907ec5` |
| SHA-256 d'insieme delle finestre prezzi troncate | `40cb4402ad44289cf0045cf8e9cd021ffdcd63e6787589331691290bc876fdd6` |

Il blocco `prosp_batch3` registra gli hash dell'input, delle previsioni, del modello, dei due snapshot e delle finestre prezzi troncate per i quattordici eventi. Non contiene outcome PROSP. I blocchi `prosp_batch1` e `prosp_batch2` e il resto del manifest sono invariati.

Orari di esecuzione (righe START/END della finestra PowerShell del titolare, salvo dove indicato): verify-split e apply-split 2026-12-02 16:28:50–16:29:14 UTC (manifest dello screen `built_at_utc` 16:29:14.235034); previsione avvio 17:12:02 UTC, file scritto alle 17:12:04.724 UTC (la riga END non è stata conservata); sigillo 17:14:50–17:14:55 UTC.

## Hash degli artefatti di provenienza

| Artefatto | SHA-256 |
|---|---|
| `config/h2_v2_1_batch3.json` | `ab68e8fab8972303651e4a30d8c2119ec42ce8a43744250849e2a01374c6a7ab` |
| `h2_v2_1_build_manifest.json` | `5361ca4cd9628c578266cc2736abf39bbac7e96ba63161b4fc863d2f8da7d434` |
| `h2_v2_1_price_source_manifest.json` | `642813631d873cd64fe235db574fb0fda61d10a8404840024ede952c9ef286ca` |
| `h2_v2_1_sec_text_manifest.json` | `b4e37e86adfb00e3b8da4be633ff02f050d4496508e535aaedcac7528a6e5bea` |
| `h2_v2_1_share_class_resolution.json` | `12d5c50f7ebb0652e7e2e54eec3befcaf3a8620b59d89ebc199e8ed1f18dc466` |
| `h2_v2_1_phase1_1_b_manifest.json` | `b9d3b4bc21c69fbe163801c21a7d5e5103aaad959e525d3d2bd1390a6180a72f` |
| `h2_v2_1_exclusions.csv` | `4290306158113389707521300d275c8d84336e99bb17ec62bb79b0cf05def596` |
| `h2_v2_1_split_adjusted_source_manifest.json` | `288d928039d722a16ca5098dd8045aa8471949d221232c56c77f1c75fd8430ed` |
| `h2_v2_1_split_coverage_audit.json` | `dae8403365a0dc707fd1047850bca38ff886e19b81cde5666fd8747ee2d9ed5d` |
| `h2_v2_1_detected_split_factors.csv` | `7852ef25667707dfa8827ec098519289fc806023792369ffeb4802b9bfaabb15` |
| Insieme dei testi SEC normalizzati (`normalized_texts_r2`, 4145 file) | `b2be2071ab1d0d2ffed4259a6c082d1833b363848a3fce1b7f59661e1ef1750f` |

## Deviazioni

### D-003 — Interruzioni operative per memoria insufficiente e sigillo il giorno successivo

Due processi lanciati in background da Claude Code sono stati chiusi da Claude Code stesso per memoria di sistema insufficiente (PC con 7,7 GB di RAM). Non si tratta di errori della pipeline. Nessun file è stato cancellato e ogni ripetizione è avvenuta in una cartella nuova.

1. **Run prezzi A1, 2026-12-01.** Avvio 15:08:13 UTC; prima richiesta `/time_series` alle 15:08:15.389 UTC, ultima alle 15:52:10.569 UTC (`MDLZ`). Scaricati 308 emittenti su 518, SPY non scaricato, manifest finale assente; `KVUE` ha risposto HTTP 400 alle 15:48:55 UTC. Il codice non riprende una run parziale e i crediti residui del giorno (circa 491) erano sotto la soglia di avvio di 550, quindi l'acquisizione è stata ripetuta il 2026-12-02 con run A2 in una cartella nuova. La cartella A1 è conservata intatta: `C:\Users\giopa\h2-v2-1-phase1-private\batch3\prices\TWELVEDATA_2026-11-30_RUN_H2V21_PHASE1_BATCH3_20261201_A1\`.
2. **Build con `normalized_texts` parziale, 2026-12-02.** Avvio 10:32:49 UTC, ultimo file scritto alle 11:07:52 UTC; 3945 file in 482 cartelle in `normalized_texts`, nessun output della build. La cartella è conservata intatta. Poiché la build accetta soltanto una cartella testi nuova e vuota, la build è stata ripetuta dal titolare con `normalized_texts_r2` (cartella creata alle 12:54:47 UTC, output `built_at_utc` 13:31:04.928 UTC). Un secondo avvio della stessa build alle 13:57:20 UTC si è fermato subito con "normalized text output must be new and empty" senza scrivere nulla; `normalized_texts_r2` e l'output della build non sono stati modificati.

Da quel momento tutti i passi pesanti sono stati lanciati dal titolare in una finestra PowerShell separata.

Conseguenza sul sigillo: per il ritardo di un giorno il sigillo è avvenuto il 2026-12-02 alle 17:14 UTC, quando l'ultima seduta XNYS completata era il 2026-12-01; il codice congelato pone `S_seal` all'ultima seduta completata al momento del sigillo, quindi `S_seal` = 2026-12-01 e non 2026-11-30. Gli input restano limitati al 2026-11-30 (target dei prezzi, richieste con fine esclusiva 2026-12-01, nessuna barra successiva negli snapshot); il modello è congelato e non è stato ristimato; non è stato osservato nessun outcome. Gli eventi con D20 ≤ `S_seal` sono 0: la prima D20 del lotto è il 2026-12-22.

Nessuna modifica al protocollo, nessuna deviazione algoritmica, nessuna nuova fonte, nessuna ristima e nessun outcome prospettico.

## Note operative sul worktree

- Prima dell'esecuzione il worktree conteneva la cartella non tracciata `neutrality_batch1_20261123/` (copia della prova di neutralità del lotto 1, file del 2026-11-23). È stata spostata, non cancellata: da `C:\Users\giopa\h2-v2-1-build-inputs\neutrality_batch1_20261123` a `C:\Users\giopa\h2_archivio_locale\neutrality_batch1_20261123`. File spostati: 4139 (153.392.767 byte). L'elenco SHA-256 precedente allo spostamento è `C:\Users\giopa\h2_archivio_locale\neutrality_batch1_20261123_SHA256.txt`, con SHA-256 `a0fc5014d2a41ff2c5fdc9dd5944ade73b7b6c3211a5c2f53e2f0661cc36c5a4`; dopo lo spostamento gli hash ricalcolati coincidono per tutti i 4139 file.
- La cartella `.pytest_batch_param_full_20261123_b/`, residuo pytest del 2026-11-23 non leggibile da git (permesso negato), è stata lasciata dove si trova e non è stata toccata. Non compare tra le modifiche di `git status` e non ha bloccato nessun passo della pipeline.
