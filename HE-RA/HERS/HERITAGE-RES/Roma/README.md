# Roma — Dataset atmosferico e ambientale 2004–2025

HE-LIX, azione 1.1.3b HE-RA, WP3, HERS — HERITAGE-RES.
Ente responsabile: CNR-ISPC, sede di Potenza.

## Contenuto e versione

Il dataset comprende 174 raster GeoTIFF: otto variabili nel periodo 2004–2025. Sette variabili hanno tutte le 22 annualità; SO₂ ne ha 20 (mancano i raster 2013 e 2014). La versione dati è quella selezionata per la consegna di dicembre 2026. Data presente nei metadati XML disponibili: 15 novembre 2026; non è una data di rilascio né certifica l’ultima modifica dei valori.

Commit di riferimento dei dati: `0a3ac5fd1a0f69d383642eed834d2aa7907076cc`.
[Versione identificata](https://github.com/MariaDanese/HE-LIX/tree/0a3ac5fd1a0f69d383642eed834d2aa7907076cc/HE-RA/HERS/HERITAGE-RES/Roma)

## Variabili

| Prefisso | Variabile | Unità | Significato temporale |
|---|---|---|---|
| NO2 | Biossido di azoto | µg/m³ | Media annua stimata |
| SO2 | Biossido di zolfo | µg/m³ | Media annua stimata |
| O3 | Ozono | µg/m³ | Media annua stimata |
| PM10 | Particolato PM₁₀ | µg/m³ | Media annua stimata |
| T | Temperatura dell’aria | °C | Media annua stimata |
| P | Precipitazione | mm/anno | Cumulata annua stimata |
| H | Umidità relativa | % | Media annua stimata |
| HNO3 | Acido nitrico | µg/m³ | Stima da ingressi medi annui |

## Specifiche spaziali

Area di destinazione: territorio comunale di Roma. Griglia rettangolare di 104 colonne × 109 righe, celle di 500 × 500 m. CRS: ETRS89 / UTM zona 33N, EPSG:25833. Estensione della griglia in metri: xmin 270000; ymin 4614500; xmax 322000; ymax 4669000. L’estensione rettangolare non coincide con la superficie coperta da celle valide. Una banda in virgola mobile a 32 bit. NoData: -3.4028234663852886e+38.

## Fonti e metodi

NO₂, SO₂, O₃ e PM₁₀ derivano dalle osservazioni delle stazioni ARPA Lazio. I dati sono stati aggregati in medie annuali; per l’interpolazione sono state considerate stazioni di Roma e nell’intorno fino a 50 km dal confine comunale. Temperatura, precipitazione e umidità relativa provengono da ARSIAL/SIARL, con stazioni nell’area e nell’intorno fino a 20 km: medie annuali per temperatura e umidità, cumulate annuali per precipitazione.

NO₂, O₃, PM₁₀ e le tre variabili meteorologiche sono stati interpolati con Empirical Bayesian Kriging (EBK). Per SO₂ è stata utilizzata l’interpolazione spaziale lineare in tutte le annualità incluse, come confermato dalla responsabile della produzione dei dati. HNO₃ è una stima empirica da NO₂, O₃, temperatura e umidità medie annue. I risultati delle funzioni dose–risposta non sono inclusi nella presente consegna.

Si tratta di aggregazione temporale e interpolazione spaziale di osservazioni puntuali. La griglia di 500 m non implica misure dirette a tale distanza né un aumento della risoluzione informativa delle osservazioni. La cartella storica `Kriging` contiene anche SO₂ interpolato linearmente e HNO₃ derivato: il nome della cartella non identifica il metodo di ciascun file.

Fonti:
- ARPA Lazio, archivio dati chimici: https://www.arpalazio.net/main/aria/sci/basedati/chimici/chimici.php
- ARSIAL/SIARL, Open Data: https://siarl.arsial.it/?page_id=2105

## File e utilizzo

I raster sono in `Kriging/AAAA/` e hanno normalmente nomi `VARIABILE_AAAA_Roma.tif`. I raster SO₂ per il 2013 e il 2014 non sono inclusi nella versione corrente. Importare i GeoTIFF nel GIS utilizzando il CRS incorporato; escludere NoData da analisi e statistiche. I file `.tfw` e `.tif.xml`, dove presenti, accompagnano i GeoTIFF. Le immagini PNG sono anteprime e non sostituiscono i raster scientifici.

L’inventario `HE_RA_HERS_Roma_inventario.csv` elenca i 174 prodotti, le caratteristiche tecniche e i checksum SHA-256. Le indicazioni metodologiche provengono dalla documentazione di progetto; l’inventario verifica la struttura dei file, non certifica la correttezza scientifica di ogni valore.

## Qualità e limiti

La disponibilità delle stazioni varia nel tempo e tra variabili. I valori raster sono stime spaziali annuali; non descrivono picchi orari, microclimi o condizioni effettive delle singole superfici. La validazione EBK è basata sul confronto leave-one-out con le stazioni e sugli indicatori MAE/RMSE; i relativi prospetti non sono inclusi nella presente cartella. Per SO₂ la rete ridotta richiede particolare cautela.

I prodotti rappresentano fattori ambientali di esposizione, non il degrado misurato sui beni. HNO₃ calcolato da ingressi medi annuali non coincide necessariamente con la media di stime orarie o giornaliere.

## Accesso e condizioni temporanee di riuso

Il dataset è pubblicamente consultabile per la documentazione e la verifica del deliverable HE-LIX. In attesa della pubblicazione scientifica di riferimento, non è concessa una licenza aperta. Salvi i diritti previsti dalla legge, le condizioni di servizio di GitHub e i diritti sulle fonti originarie, il riuso, la redistribuzione, la modifica e l’impiego del dataset in pubblicazioni o altri prodotti richiedono il preventivo consenso scritto dei titolari dei diritti.

La visibilità pubblica consente la consultazione e le funzioni di copia e fork previste da GitHub; non comporta di per sé un’autorizzazione generale al riuso. Le condizioni sono riportate nel file [LICENSE.md](LICENSE.md) di questa cartella e riguardano il dataset Roma e la relativa documentazione, non gli altri materiali del repository.

Dopo la pubblicazione scientifica si prevede un rilascio liberamente riutilizzabile secondo una licenza esplicita, da definire e pubblicare. Nessuna licenza aperta futura entra in vigore automaticamente con il presente avviso. Per richieste di autorizzazione, contattare i responsabili del dataset presso CNR-ISPC, sede di Potenza, attraverso i recapiti istituzionali.

## Attribuzione e citazione

Autori e citazione bibliografica definitiva saranno indicati al rilascio aperto. Il riconoscimento del finanziamento riportato sotto non sostituisce la citazione del dataset. Non è assegnato un DOI a questa consegna.

## Acknowledgments

This work was carried out within the framework of the project **MI 1_93245070870_0002311 (MI2311 “HE-LIX”)** funded under the Italian National Programme “Research, Innovation and Competitiveness for the Green and Digital Transition 2021–2027” (PN RIC 2021–2027), D.D. MUR No. 307 of 18 March 2025, co-funded by the European Union. The activities presented in this deliverable were carried out within Project **HE-RA**, Action 1.1.3b, Heritage Empowerment through Regional Alliances, CUP: **B62F26001140005**.
