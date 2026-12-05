# Opera+ · Specifica dei badge di completamento

Questa repository raccoglie le mini-locandine **«Corso completato»** di Opera+. Prima di creare un nuovo badge, confrontalo con i riferimenti qui sotto. Il file SVG è la grafica del badge: non è, da solo, una credenziale Open Badge verificabile e non certifica una competenza. L’aggiunta di una grafica non richiede modifiche a JD Learn.

## Requisito: disegno vettoriale nativo

I nuovi badge si disegnano direttamente in SVG con forme e tracciati vettoriali. Un PNG o un’altra immagine raster dentro un involucro SVG **non è conforme**, anche se il file ha estensione `.svg`. Non usare immagini incorporate, immagini remote, `<image>`, `<foreignObject>` o data URI.

I badge già pubblicati con illustrazioni PNG incorporate sono asset storici: restano riferimenti **solo visivi**, non modelli tecnici. Eventuali ridisegni vettoriali degli asset storici vanno concordati separatamente; non sostituirli in occasione di una nuova aggiunta.

## Riferimenti visivi

| Badge approvato | Cosa riprendere |
| --- | --- |
| [Il barbiere di Siviglia](il-barbiere-di-siviglia.svg) | Formato verticale stretto, marchio in alto, titolo avorio e illustrazione a grandi campiture. |
| [La sonnambula](la-sonnambula.svg) | Angoli esterni stondati e fascia inferiore avorio incassata, con il bordino scuro visibile. |
| [Le convenienze ed inconvenienze teatrali](le-convenienze-ed-inconvenienze-teatrali.svg) | Titolo lungo disposto su tre righe, senza abbreviazioni. |
| [Nixon in China](nixon-in-china.svg) | Composizione recente: soggetto illustrato, titolo e fascia inferiore. |

## Regole grafiche

- **Sagoma:** mini-locandina verticale da **366 × 552 px**; nessun margine esterno. Angoli esterni **stondati**, non squadrati: nel nuovo SVG usare un raggio di **18 px** come riferimento tecnico. La stondatura deve vedersi anche su uno sfondo non bianco; non simularla con quattro angoli bianchi.
- **Testata:** `OPERA+` centrato in avorio, con due filetti sottili ai lati. Non cambiare il marchio.
- **Titolo:** serif ad alto contrasto, stretto, in maiuscolo avorio. Disporlo su una, due o tre righe, anche quattro se il titolo lo richiede. Spezzare tra parole, non troncare né abbreviare. Controllare apostrofi, accenti e punteggiatura anche nelle maiuscole. Nel nome accessibile, usare il titolo in forma editoriale, non tutto maiuscolo.
- **Illustrazione:** uno o pochi simboli riconoscibili e specifici dell’opera, con grandi forme piatte, fondo scuro saturo e pochi colori d’accento. La palette e il soggetto variano da titolo a titolo; geometria, gerarchia e tipografia restano coerenti. Niente fotografia, effetti 3D, ombre esterne o testo aggiuntivo.
- **Fascia inferiore:** rettangolo **avorio incassato**, con angoli ammorbiditi e il colore del badge visibile ai lati e sotto. Come guida, lasciare circa **9–12 px** di bordino sui lati e in basso. Al centro, `CORSO COMPLETATO` in sans serif scuro, maiuscolo e spaziato. La fascia non deve arrivare al bordo esterno.

## Come preparare i file

1. **Verifica il titolo** e cerca un eventuale duplicato in repository. In caso di omonimia, non assegnare d’ufficio un compositore o un’opera a una grafica non ancora identificata.
2. **Disegna direttamente su una tavola SVG da 366 × 552.** Riprendi da un badge approvato proporzioni e impostazione, non il suo codice se contiene un raster. Costruisci l’illustrazione con elementi SVG come `<path>`, `<rect>`, `<circle>` e `<polygon>`, raggruppati per parti. Non inserire o autotracciare un PNG come passaggio ordinario.
3. **Esporta un SVG autonomo per opera, nella radice della repo.** Converti le scritte visibili in tracciati vettoriali prima della pubblicazione, così il risultato non dipende dai font installati. Conserva il titolo dell’opera come testo nel nodo accessibile `<title>`. Niente immagini, font esterni, script o altre dipendenze.
4. **Nomina il file** in minuscolo ASCII, con trattini tra le parole e senza punteggiatura; mantieni le grafie corrette nel disegno e nel titolo accessibile. Esempi: `pelleas-et-melisande.svg`, `l-olandese-volante.svg`, `mitridate-re-di-ponto.svg`.

Esempio di richiesta per il disegno:

> Disegna direttamente in SVG nativo. Usa solo forme e tracciati: niente immagini raster incorporate. Segui il badge Opera+ di riferimento per l’aspetto: mini-locandina 366 × 552, angoli stondati, marchio OPERA+ con filetti, titolo «[TITOLO ESATTO]» in serif stretto avorio, [SIMBOLO DELL’OPERA] a grandi campiture su fondo [COLORE]. In basso, fascia avorio incassata con bordino scuro visibile e la sola dicitura CORSO COMPLETATO.

### Struttura SVG

Questo è uno scheletro, non un badge finito: sostituisci i commenti con i tracciati del marchio, del titolo e dell’illustrazione, poi aggiungi la dicitura inferiore come tracciati. Gli angoli fuori dalla sagoma restano trasparenti.

```svg
<svg xmlns="http://www.w3.org/2000/svg"
     width="366" height="552" viewBox="0 0 366 552"
     role="img" aria-labelledby="badge-title">
  <title id="badge-title">Opera+ · TITOLO · Corso completato</title>
  <defs>
    <clipPath id="badge-outline" clipPathUnits="userSpaceOnUse">
      <rect x="0" y="0" width="366" height="552" rx="18"/>
    </clipPath>
  </defs>
  <g clip-path="url(#badge-outline)">
    <rect width="366" height="552" fill="#103b40"/>
    <!-- Tracciati della testata, del titolo e dell’illustrazione -->
    <rect x="10" y="501" width="346" height="41" rx="6" fill="#fff1d2"/>
    <!-- Tracciati della dicitura CORSO COMPLETATO -->
  </g>
</svg>
```

## Verifica prima di pubblicare

- [ ] Aprire l’SVG renderizzato e confrontarlo fianco a fianco con uno dei riferimenti, su sfondo chiaro e scuro: controllare sagoma, bordino e fascia inferiore.
- [ ] Leggere **il titolo e la dicitura nel disegno**, non solo nei metadati. Verificare che il titolo resti leggibile anche a circa **96 px di larghezza** e che non tocchi i bordi.
- [ ] Verificare XML, dimensioni, `viewBox`, titolo accessibile, presenza dei tracciati di illustrazione e lettering e assenza di <code>&lt;image&gt;</code>, data URI e dipendenze esterne. Ingrandire il disegno per controllare che le forme rimangano nitide.
- [ ] Salvo richiesta esplicita, il commit contiene **solo gli SVG nuovi**. Non ridisegnare, rinominare o sostituire i badge già approvati. Se si correggono solo i bordi di un badge, conservare disegno e titolo senza rigenerarli.
- [ ] Dopo la pubblicazione, verificare su `main` che siano presenti tutti i file richiesti e che il diff non contenga modifiche inattese.
