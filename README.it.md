# Horizon 180–360

[English](README.md) · **Italiano**

Ho realizzato Horizon con l’aiuto dell’intelligenza artificiale per aprire una foto o un video panoramico, guardarmi intorno e capire come la fotocamera ha registrato la scena. Il lettore è racchiuso in un solo file HTML e si usa dal telefono o dal computer. Puoi provarlo subito con il lago alpino incluso nella pagina.

[**Apri nel browser**](https://patch-inc.github.io/horizon-180-360/) · [Scarica HTML](https://github.com/Patch-inc/horizon-180-360/releases/download/web-2026-12-27/Horizon-180-360-mobile.html) · [Note e checksum](https://github.com/Patch-inc/horizon-180-360/releases/tag/web-2026-12-27)

![Il lago alpino nella visuale a 360°](screenshots/lake.png)

## Provalo in un minuto

1. Su GitHub scegli **Code → Download ZIP**, estrai l’archivio e apri [`index.html`](index.html) con un browser moderno. Se il telefono mostra solo un’anteprima, scegli **Apri nel browser**. Non devi installare o compilare nulla.
2. Seleziona **Esplora il lago**. Trascina il panorama per guardarti intorno, allarga due dita per ingrandire e premi **R** o il pulsante **Centra visuale** per tornare al punto di partenza.
3. Scegli **Apri file** oppure trascina una foto o un video sulla pagina. Horizon apre un file alla volta.

Per verificare come si muove la visuale, scegli **Visuale → Apri la griglia di prova a 360°**. Trascina fino a vedere **FRONTE**, **DESTRA**, **DIETRO** e **SINISTRA**, poi guarda in alto e in basso. La griglia sostituisce il contenuto aperto.

Il menu con il globo offre 18 lingue. Al primo avvio l’interfaccia è in italiano. In alcune lingue i messaggi tecnici rimangono in inglese.

<details>
<summary>La griglia di prova a 360°</summary>

![La griglia di prova a 360°](screenshots/grid.png)

</details>

## Quale formato scelgo?

Parti da **Visuale → Interpretazione del file → Automatica**. Se la scena appare deformata o sdoppiata, scegli **Mostra originale** e osserva il fotogramma intero. Per scegliere l’impostazione corretta contano sia l’angolo di ripresa sia la disposizione delle immagini.

| Cosa vedi nell’originale | Impostazione da provare |
| --- | --- |
| Un panorama completo già unito, di solito largo il doppio dell’altezza | **360° · monoscopico** |
| Due immagini simili affiancate che mostrano la scena davanti a te | **180° · stereoscopico SBS** |
| Una sola immagine della semisfera frontale | **180° · monoscopico** |
| Due panorami uno sopra l’altro | Seleziona **180°** o **360°** con disposizione **sopra/sotto** |
| Due panorami sferici completi affiancati | **360° · stereoscopico SBS** |
| Una foto o un video tradizionale | **Immagine originale · piatta** |

Per esempio, un fotogramma da 3840 × 1920 pixel può contenere un solo panorama a 360° oppure due immagini da 1920 × 1920 di una scena VR180. Se vedi due immagini quasi uguali, prova il formato 180° SBS e passa da **Sinistro** a **Destro**. Sullo schermo Horizon mostra **un occhio alla volta**.

**Vedi due cerchi ripresi da una fotocamera a 360°?** Le lenti anteriore e posteriore riprendono direzioni diverse. Prima unisci le due riprese nel programma della fotocamera, poi esporta un panorama equirettangolare in formato 2:1, come JPG o MP4. Se apri un file INSV o LRV, Horizon mostra le istruzioni per l’importazione. Per le fotocamere Insta360 trovi i passaggi nella [guida all’esportazione da Studio](https://onlinemanual.insta360.com/studio/en-us/operation-guide/file-management/instructions-for-vr-panoramic-video-editing-and-export).

## Comandi

| Operazione | Mouse, tocco o tastiera |
| --- | --- |
| Guardarsi intorno | Trascina con il dito o il mouse, oppure usa **Maiusc + frecce** |
| Spostare la visuale a 360° | Rotellina per l’asse verticale, **Maiusc + rotellina** per quello orizzontale |
| Regolare lo zoom | Usa due dita o i tasti **+ / −**. A 360° usa **Ctrl + rotellina**, a 180° basta la rotellina |
| Centrare la visuale e ripristinare lo zoom | **R** |
| Schermo intero | **F** |
| Riprodurre o mettere in pausa un video | **Barra spaziatrice** |
| Saltare di 10 secondi | **← / →** |
| Disattivare o riattivare l’audio | **M** |

Se una scorciatoia non risponde, chiudi i pannelli aperti e fai clic sul panorama. In **Visuale** puoi raddrizzare una ripresa inclinata con **Rotazione dell’orizzonte**. In **Aspetto** puoi scegliere il tema chiaro o scuro, oppure impostare gli orari del cambio automatico in base all’ora locale.

## File, qualità e conversione

- **Foto.** Il browser decodifica JPEG, PNG, WebP e AVIF. Quando apri un DNG, Horizon avvia lo sviluppo RAW. Se fallisce, puoi provare l’anteprima JPEG incorporata, quando presente. La sua risoluzione può essere inferiore a quella dell’originale.
- **Video.** Il lettore accetta file MP4, M4V, MOV, WebM, MKV e AVI. La riproduzione dipende dai codec disponibili nel browser. In **File e qualità** trovi il codec rilevato, la risoluzione decodificata, le dimensioni della texture e, quando disponibili, i fotogrammi persi.
- **Grafica lenta o instabile.** Prova la qualità **Leggera**, poi porta **Risoluzione dell’immagine** a 4096 o 2048 pixel. La prima impostazione regola quanti pixel vengono disegnati sullo schermo. La seconda ridimensiona la copia usata per la visualizzazione e lascia intatto l’originale. Horizon usa WebGL e, se necessario, può passare a una modalità Canvas a risoluzione ridotta.

**Converti video** è una funzione sperimentale. Se il codec video è incompatibile, scegli **Converti in H.264 + AAC**. Se il video si vede e il problema riguarda solo l’audio, **Copia video + converti audio** conserva il flusso video. Il convertitore usa la prima traccia video e la prima traccia audio disponibile. Esclude i sottotitoli e le tracce aggiuntive.

Premi **Salva MP4 convertito** prima di chiudere il file o aprirne un altro. Il risultato rimane in memoria finché non lo salvi. Il lettore blocca la conversione dei file da 2 GiB in su. Anche file più piccoli possono esaurire la memoria del dispositivo. Quando riapri l’MP4, potresti dover selezionare di nuovo il formato panoramico.

## Cosa resta sul dispositivo

La pagina scaricata permette di usare offline le dimostrazioni e i formati leggibili direttamente dal browser. Horizon legge i file selezionati in locale, senza caricarli su un server. Se il browser lo consente, conserva le preferenze per la lingua e l’aspetto.

Due operazioni richiedono componenti esterni da **jsDelivr**. Per scaricarli serve una connessione, a meno che siano già nella cache. Il codice scaricato viene eseguito in un processo di lavoro del browser e tratta il file sul dispositivo. Per lavorare interamente offline, usa le dimostrazioni o file che il browser sa decodificare direttamente.

| Operazione | Componente esterno | Licenza dichiarata nel pacchetto |
| --- | --- | --- |
| Apertura di un DNG | [dcraw.js](https://github.com/zfedoran/dcraw.js) di Zelimir Fedoran | [dcraw 1.0.3 · GPL-2.0](https://cdn.jsdelivr.net/npm/dcraw@1.0.3/package.json) |
| Avvio della conversione in MP4 | [FFmpeg.wasm](https://github.com/ffmpegwasm/ffmpeg.wasm) e i suoi collaboratori | [@ffmpeg/core 0.12.10 · GPL-2.0-or-later](https://cdn.jsdelivr.net/npm/@ffmpeg/core@0.12.10/package.json) |

Il repository rimanda a questi componenti facoltativi tramite URL. Le licenze indicate riguardano i rispettivi componenti.

## Come funziona il riconoscimento automatico

Nel file HTML trovi l’interfaccia, gli stili, il codice JavaScript, gli shader per la grafica, l’immagine del lago e il generatore della griglia di prova. Il lettore cerca i metadati standard GPano/XMP nei JPEG, Spherical Video V1/V2 nei file MP4 o MOV e le informazioni sulla proiezione nelle intestazioni Matroska o WebM. Quando i dati sono compatibili, può applicare ritaglio, orientamento e disposizione degli occhi.

Se mancano i metadati, nome del file e dimensioni del fotogramma forniscono solo indizi. Con intestazioni molto grandi, XMP esteso o più tracce video può servire una scelta manuale. Questa scelta esclude il ritaglio e l’orientamento ricavati dai metadati. Per ripristinarli, seleziona **Rileggi formato**.

Horizon supporta i panorami equirettangolari e la proiezione fisheye equidistante ideale per i contenuti a 180°. L’uscita è SDR a 8 bit. Il lettore non offre modalità WebXR per visori, controlli con i sensori di movimento, unione delle lenti, geometrie VR180 calibrate o uscita HDR nativa.

## Come ho usato l’intelligenza artificiale

Ho usato ChatGPT e OpenAI Codex per aiutarmi a sviluppare il lettore e documentarne i comandi e i limiti. Per mostrare le immagini, Horizon usa le funzioni del browser e i decodificatori multimediali. Non invia le foto o i video a un servizio di intelligenza artificiale.
