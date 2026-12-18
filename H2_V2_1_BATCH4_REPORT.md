# H2 V2.1 — Lotto prospettico 4

Avvio delle acquisizioni: 2026-12-14 (Europe/Rome). Data di completamento (sigillo): 2026-12-18 (Europe/Rome).

## Confini e codice

| Voce | Valore |
|---|---|
| Branch | `research/h2-v2-1-build-inputs` |
| Commit padre (sigillo lotto 3) | `af39c061f63c80b7fce12976bdac32032ffa1d08` |
| Modifiche a codice, algoritmi, filtri o modello | Nessuna |
| Finestra `reference_session_date` | 2026-12-01–2026-12-11 |
| `price_target_session` | 2026-12-11 |
| `price_run_id` | `H2V21_PHASE1_BATCH4_20261216_A3` (vedi D-006) |
| Modello congelato SHA-256 | `16a74ac113444dc6cc4d2c27c4f01ad1dd1aa462232dc55303677f07a89db087` |
| Nuova stima del modello | No |
| Outcome PROSP caricati o calcolati | No |

Il lotto è stato eseguito con il codice invariato del commit padre e con `config/h2_v2_1_batch4.json`. I campi `expected_*` sono stati compilati nello stesso ordine dei lotti 2 e 3: hash del modello alla creazione; hash d'insieme dei prezzi non rettificati dopo la loro acquisizione; hash d'insieme dei prezzi rettificati e numero di ticker dopo la loro acquisizione; hash dell'input dopo l'applicazione dello screen split; hash delle previsioni dopo la previsione.

## Snapshot sorgente

Gli orari provengono dai manifest e dai log; dove il manifest non registra la fine, la fonte è indicata.

| Fonte | Periodo acquisizione UTC | SHA-256 d'insieme | SHA-256 manifesto |
|---|---|---|---|
| SEC, cutoff fisso 2026-12-14 17:00:00 UTC | download 2026-12-14 17:05:24.430–18:50:58.437 UTC (esecuzione 1); indice e manifest riscritti dall'esecuzione 2 alle 18:54:28.689 e 18:56:13.823 UTC (data di ultima modifica dei file, il manifest non ha un campo di fine); vedi D-004 | `6dc2733a31c506262b407cabc6c30aed8e6ef9e6733394b55e47ae2be2258b8d` | `8e3f7fc0b066c954a3ac69258d63255c81100a2f619a4a4145710afc1ad91097` |
| Twelve Data `time_series`, `adjust=none`, target 2026-12-11, richiesta fino al 2026-12-12 esclusivo, run A3 | 2026-12-16 18:04:30.316–19:20:36.143 UTC | `3ef76ba7e02067ca2650d7eecb1bc058fa85a48df65ea29e171a955ca1ab8106` | `c4b847d469be0f0946933881e069b80e7999b473c47a24e5e32e2b8285d61b34` |
| Twelve Data `time_series`, `adjust=splits`, 107 ticker DEV/PROSP, stessi estremi | 2026-12-17 17:02:17.252912–17:17:55.967512 UTC | `6380ba9171763531c659bb57075776df5771f2a37df055fb6e5310a01fb7d6c9` | `e69bc79a70659f184d76e9c1da6d3b6bd5039c258ff76c7335ebbfa37bdd8451` |

Indice SEC `sec_corpus_index.json`: `80e5ab67c3a35ca4907f384128defae666b3a725df658049a6f40c8989e0a589`. Le acquisizioni SEC e tutti i passi pesanti sono stati lanciati dal titolare in una finestra PowerShell separata.

Gli snapshot sono nuovi, separati da quelli dei lotti 1–3 e conservati localmente fuori dal repository in `C:\Users\giopa\h2-v2-1-phase1-private\batch4\`. Non sono state mescolate fonti.

Controlli sugli snapshot:

- SEC: 518 emittenti, pari a `REGISTRY.supported` (ticker e CIK). 5331 risorse in cache, tutte con `.meta.json` e HTTP 200 (518 companyfacts, 559 submissions, 4254 complete submissions). Nessun filing con accettazione successiva al cutoff; il più recente è del 2026-12-14 13:15:22 UTC.
- `adjust=none` (A3): 518 emittenti. 513 `ACTIVE_COMPLETE` fino al 2026-12-11, 3 `PROVIDER_FAILURE` con HTTP 400 "No data is available on the specified dates" (`KVUE`, `SKYD` con simbolo `PSKY`, `WBD`), 2 `ACTIVE_MISSING_LATEST` (`AES`, ultima barra 2026-12-04, come nella run A1; `TECH`, ultima barra 2026-12-02, osservato per la prima volta perché nella run A1 era tra i ticker falliti per rete assente). `coverage_gate.ready` = false con questi cinque ticker bloccanti; la build non legge il gate. Nessuno dei cinque ha filing SEC nel periodo 2026-12-01–2026-12-11, quindi nessun evento del lotto è coinvolto. Un solo nuovo tentativo: `SRE`, tentativo 1 `ConnectionError` alle 19:06:32 UTC, tentativo 2 HTTP 200, esito `ACTIVE_COMPLETE`. 519 richieste `/time_series` tra le 18:04:30.99 e le 19:19:45.05 UTC; intervallo massimo tra due richieste 59,3 s.
- `adjust=splits`: 107 ticker su 107 `ACTIVE_COMPLETE`, tutti con ultima barra 2026-12-11 e risposta finale HTTP 200; un solo blocco di acquisizione con stato `COMPLETE` (crediti giornalieri disponibili all'avvio: 799). Un solo nuovo tentativo: `ISRG`, tentativo 1 `ConnectionError` alle 17:09:25 UTC, tentativo 2 HTTP 200. `SPCX` inizia il 2026-06-11 (128 barre); gli altri 106 dal 2025-08-25.
- `verify-sources` (2026-12-17) e `verify-split-factors` (2026-12-18): EXIT 0, hash d'insieme coincidenti con quelli dei manifest.

L'universo split di 107 ticker è l'unione dei 101 ticker presenti negli input DEV e PROSP_BATCH4 e dei ticker delle esclusioni DEV/PROSP_BATCH4 diverse da `DUPLICATE_SHARE_CLASS` (`split_factor_universe`). Le esclusioni ammesse sono 11 righe DEV: 6 `NO_EX99` aggiungono `APO`, `EOG`, `EQT`, `FANG`, `REGN`, `WDAY`; le 5 righe `PAIRING_FALLBACK`/`FISCAL_PERIOD_UNKNOWN` (`NEE`, `PLD`, `SPCX`) riguardano ticker già presenti nell'input DEV.

## Input e controllo split

| Conteggio | Valore |
|---|---:|
| Eventi candidati PROSP_BATCH4 | 19 |
| Ammissibili finali PROSP_BATCH4 | 19 |
| Esclusi PROSP_BATCH4, qualsiasi motivo | 0 |
| Esclusi `CORPORATE_ACTION_SPLIT` | 0 |
| Esclusi `SPLIT_CHECK_UNAVAILABLE` | 0 |
| Fattori di rettifica rilevati nell'universo controllato | 1 |
| Fattori che intersecano una finestra evento PROSP_BATCH4 | 0 |

I 19 eventi hanno seduta di riferimento 2026-12-01 (2), 2026-12-02 (5), 2026-12-03 (3), 2026-12-07 (1), 2026-12-08 (4), 2026-12-09 (3) e 2026-12-10 (1); 17 con documento EX-99.1 e 2 con EX-99. Gli 8-K con item 2.02 accettati nel periodo sono 20: oltre ai 19, `CPRT` (2026-12-01 11:30:40 UTC, prima dell'apertura) ha seduta di riferimento 2026-11-30 ed è escluso con `OUTSIDE_SAMPLE_WINDOW`. Le esclusioni con campione `UNASSIGNED` (9, motivo `TIMING_INTRADAY`, comunicati dal 2026-10-13 al 2026-11-12) cadono fuori dalla finestra del lotto.

Il fattore rilevato è `NFLX`, data 2025-11-17 (seduta precedente 2025-11-14), rapporto 10. Il file dei fattori rilevati è identico a quello dei lotti 2 e 3 (`7852ef25…`). `NFLX` non ha eventi PROSP_BATCH4, quindi il fattore resta fuori da ogni intervallo secondo la regola congelata `price_window_start < detected_split_date <= reference_session_date`. L'audit di copertura non elenca ticker non attivi né eventi non verificabili.

L'input finale `h2_v2_1_inputs_prosp_batch4.csv` ha SHA-256 `541a2cf0555f73d698bc08b5e99609c8ea1b8892a831f002c4376a69eb901b58`, identico all'output della build: lo screen split non ha rimosso eventi.

La pipeline invariata produce anche una copia tecnica DEV (`dc9d35d78c5b2a2b239450590c98b5269e17a6fdb941151500fad630d110439b`, 84 righe, 81 ammissibili). Non è un nuovo snapshot DEV, non sostituisce il file congelato D-001 e non è inclusa tra gli artefatti di consegna del lotto 4.

## Previsioni e sigillo

| Voce | Valore |
|---|---|
| Eventi con previsioni | 19 |
| Eventi non previsti | 0 |
| SHA-256 `h2_v2_1_predictions_batch4.csv` | `03dbc3b27ad44de178adfb609abc8c8c1e402746020b88a33863e4b74d4ec329` |
| `S_seal` | 2026-12-17 (vedi D-007) |
| D20 degli eventi del lotto | 2026-12-30, 2026-12-31, 2027-01-04, 2027-01-06, 2027-01-07, 2027-01-08, 2027-01-11 |
| Eventi del lotto con D20 ≤ `S_seal` | 0 |
| SHA-256 `H2_V2_1_SEAL_MANIFEST.json` prima del blocco `prosp_batch4` | `82bfb6b5af7b849e6a705715e89a82c8815cb6bd692090f9fb43fa61d4907ec5` |
| SHA-256 `H2_V2_1_SEAL_MANIFEST.json` dopo il blocco `prosp_batch4` | `c902fcb0294194c55ec8a5e8ef175f9072b7a433b99262b2396eac2faedd4467` |
| SHA-256 d'insieme delle finestre prezzi troncate | `a10910a9f924426c5cd75315fb2ea58d1503b047e04cab98e860529fa8946cad` |

Il blocco `prosp_batch4` registra gli hash dell'input, delle previsioni, del modello, dei due snapshot e delle finestre prezzi troncate per i diciannove eventi. Non contiene outcome PROSP. Il confronto con la versione del commit padre mostra un solo blocco aggiunto (`prosp_batch4`) e nessun blocco rimosso o modificato. `verify-batch-neutrality`: EXIT 0.

Orari di esecuzione (righe START/END): build 2026-12-17 13:20:45.429–14:00:53.686 UTC (`built_at_utc` 14:00:53.117); acquisizione split 17:02:13.693–17:17:56.368 UTC; apply-split 2026-12-18 07:07:31.080–07:07:50.887 UTC (`built_at_utc` 07:07:50.624184); previsione 07:08:08.286–07:08:09.652 UTC; sigillo 07:08:19.009–07:08:25.867 UTC.

## Hash degli artefatti di provenienza

| Artefatto | SHA-256 |
|---|---|
| `config/h2_v2_1_batch4.json` | `de30d5b637a2d39ee49b8fb545daf3e777065b73ee0b72a0587a8277b6aa45c4` |
| `h2_v2_1_build_manifest.json` | `875b5ba16dde8581bf2dffe1f6dfec496acbc3037001c7f10e26ee563cdea24b` |
| `h2_v2_1_price_source_manifest.json` | `c4b847d469be0f0946933881e069b80e7999b473c47a24e5e32e2b8285d61b34` |
| `h2_v2_1_sec_text_manifest.json` | `4399a70d8e007bc5be86525d4e4a7e35875423e5eb8d13efaf491acf937d36f9` |
| `h2_v2_1_share_class_resolution.json` | `0fc0fa000e1e9c71972acced8a6d5e56bac4356cef4e492a9ec59955888a39ff` |
| `h2_v2_1_phase1_1_b_manifest.json` | `31b2ae6b5e5686a7eb07d676836f2175e7fe6e691b3e8c341926cca1103187ae` |
| `h2_v2_1_exclusions.csv` | `09d2cadf37c90bb13c18070365edee83d8d8075e93398043722bb3d9eb626325` |
| `h2_v2_1_split_adjusted_source_manifest.json` | `e69bc79a70659f184d76e9c1da6d3b6bd5039c258ff76c7335ebbfa37bdd8451` |
| `h2_v2_1_split_coverage_audit.json` | `44f40ab43d3e8d8f55bfb93c3756f0f751a680d1e5f6594d32ac996e50763611` |
| `h2_v2_1_detected_split_factors.csv` | `7852ef25667707dfa8827ec098519289fc806023792369ffeb4802b9bfaabb15` |
| Insieme dei testi SEC normalizzati (`normalized_texts`, 4164 file) | `37159199cb00ed1b2dab34db0cdd0075301ec3e9cc2bfc3575c7be5ee9f99c69` |

## Deviazioni

Nessuna deviazione tocca il protocollo, gli algoritmi, il modello o le fonti. Sono tutte operative. Nessun file è stato cancellato e ogni ripetizione è avvenuta in una cartella nuova o, per la SEC, nella stessa cartella con la cache riusata.

### D-004 — Acquisizione SEC eseguita due volte

Esecuzione 1: cutoff 2026-12-14 16:00:00 UTC, START 17:05:22.351 UTC, END 18:52:46.106 UTC; il suo manifest (`8a3981cb…9d20e45`) è stato sovrascritto. Esecuzione 2: cutoff 2026-12-14 17:00:00 UTC, START 18:52:46.147 UTC, indice scritto alle 18:54:28.689 UTC e manifest alle 18:56:13.823 UTC (data di ultima modifica dei file). Tutte le risorse in cache sono state scaricate tra le 17:05:24.430 e le 18:50:58.437 UTC, cioè durante l'esecuzione 1; l'esecuzione 2 non ha scaricato nulla e ha riusato la cache. Il codice è fail-closed: non scrive indice né manifest se una risorsa fallisce. Il corpus finale è quello con cutoff 17:00 UTC e nessun filing lo supera.

### D-005 — Prima build fallita per config non valida

2026-12-16 09:26:55–09:27:01 UTC: `config/h2_v2_1_batch4.json` conteneva lo script PowerShell che doveva scriverlo, non il JSON. La build si è fermata senza scrivere output. Il config è stato riscritto lo stesso giorno; la build valida è quella del 2026-12-17.

### D-006 — Prezzi `adjust=none`: run A1 e A2 conservate, run A3 usata

1. **A1** (`TWELVEDATA_2026-12-11_RUN_H2V21_PHASE1_BATCH4_20261214_A1`), 2026-12-14 18:10:34.387 UTC – 2026-12-15 13:04:45.879 UTC. Il PC è andato in sospensione: nessuna richiesta tra le 18:59:44 UTC del 14/12 e le 07:00:26 UTC del 15/12; dalle 07:00 alle 07:54 UTC 124 ticker (da `NOW` a `TXT`) sono falliti con `ReadTimeout`/`ConnectionError` per rete assente dopo il risveglio. Esito: 391 `ACTIVE_COMPLETE`, 126 `PROVIDER_FAILURE`, 1 `ACTIVE_MISSING_LATEST`. Non usata; conservata intatta.
2. **A2** (`..._20261216_A2`), avvio 2026-12-16 15:31:06.623 UTC: 49 richieste tutte HTTP 200 (da `A` ad `AVGO`), poi finestra e processo chiusi dall'esterno con memoria quasi esaurita (867 MB liberi su 7930 alle 15:39 UTC). Nessun manifest. Conservata intatta.
3. **A3, primo tentativo** da task pianificato, 2026-12-16 16:23:36.366 UTC: uscita `0xC000013A` (STATUS_CONTROL_C_EXIT) dopo circa 2 s, cartella non creata, nessun credito usato. Il task è stato eliminato.
4. **A3** usata: lanciata dal titolare dalla propria finestra PowerShell la sera del 2026-12-16 (vedi Snapshot sorgente).

Dopo A2 le impostazioni di sospensione e ibernazione sono state ripristinate ai valori originali (10800 s con alimentatore, 2700 s a batteria).

### D-007 — Sigillo quattro sedute dopo il target dei prezzi

Tra il target dei prezzi (2026-12-11) e `S_seal` ci sono quattro sedute XNYS: 2026-12-14, 15, 16 e 17 (calendario `exchange_calendars` 4.13.2 del codice). Per le ripetizioni D-004–D-006 il sigillo è avvenuto il 2026-12-18 alle 07:08 UTC, quando l'ultima seduta XNYS completata era il 2026-12-17; il codice congelato pone `S_seal` all'ultima seduta completata al momento del sigillo, quindi `S_seal` = 2026-12-17 e non 2026-12-11. Gli input restano limitati al 2026-12-11 (target dei prezzi, richieste con fine esclusiva 2026-12-12, ultima barra di tutti gli snapshot ≤ 2026-12-11); il modello è congelato e non è stato ristimato; non è stato osservato nessun outcome. Gli eventi con D20 ≤ `S_seal` sono 0: la prima D20 del lotto è il 2026-12-30.

## Note operative sul worktree

- `config/*.json` è escluso da `.gitignore`; il config del lotto è aggiunto con `git add -f`, come nei lotti precedenti. Lo stesso vale per gli artefatti in `research/`.
- In `research/h2_v2_1_phase1_batch4/` restano localmente anche i tre CSV della build (identici a quelli in `research/h2_v2_1_phase1_1_split_factors_batch4/`); come nel lotto 3 si versionano solo i quattro JSON.
- La cartella `.pytest_batch_param_full_20261123_b/` (permesso negato a git) non è stata toccata.
