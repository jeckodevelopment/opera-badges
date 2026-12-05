# Opera+ · Specifica dei badge di completamento

Questa repository raccoglie le mini-locandine **«Corso completato»** di Opera+. Prima di creare un nuovo badge, confrontalo con i riferimenti qui sotto. Il file SVG è la grafica del badge: non è, da solo, una credenziale Open Badge verificabile e non certifica una competenza. L’aggiunta di una grafica non richiede modifiche a JD Learn.

## Riferimenti visivi

| Badge approvato | Cosa riprendere |
| --- | --- |
| [Il barbiere di Siviglia](il-barbiere-di-siviglia.svg) | Formato verticale stretto, marchio in alto, titolo avorio e illustrazione a grandi campiture. |
| [La sonnambula](la-sonnambula.svg) | Angoli esterni stondati e fascia inferiore avorio incassata, con il bordino scuro visibile. |
| [Le convenienze ed inconvenienze teatrali](le-convenienze-ed-inconvenienze-teatrali.svg) | Titolo lungo disposto su tre righe, senza abbreviazioni. |
| [Nixon in China](nixon-in-china.svg) | Esempio recente per composizione e struttura del file SVG. |

## Regole grafiche

- **Sagoma:** mini-locandina verticale da **366 × 552 px**; nessun margine esterno. Angoli esterni **stondati**, non squadrati: nel nuovo SVG usare un raggio di **18 px** come riferimento tecnico. La stondatura deve vedersi anche su uno sfondo non bianco; non simularla con quattro angoli bianchi.
- **Testata:** `OPERA+` centrato in avorio, con due filetti sottili ai lati. Non cambiare il marchio.
- **Titolo:** serif ad alto contrasto, stretto, in maiuscolo avorio. Disporlo su una, due o tre righe, anche quattro se il titolo lo richiede. Spezzare tra parole, non troncare né abbreviare. Controllare apostrofi, accenti e punteggiatura anche nelle maiuscole. Nel nome accessibile, usare il titolo in forma editoriale, non tutto maiuscolo.
- **Illustrazione:** uno o pochi simboli riconoscibili e specifici dell’opera, con grandi forme piatte, fondo scuro saturo e pochi colori d’accento. La palette e il soggetto variano da titolo a titolo; geometria, gerarchia e tipografia restano coerenti. Niente fotografia, effetti 3D, ombre esterne o testo aggiuntivo.
- **Fascia inferiore:** rettangolo **avorio incassato**, con angoli ammorbiditi e il colore del badge visibile ai lati e sotto. Come guida, lasciare circa **9–12 px** di bordino sui lati e in basso. Al centro, `CORSO COMPLETATO` in sans serif scuro, maiuscolo e spaziato. La fascia non deve arrivare al bordo esterno.

## Come preparare i file

1. **Verifica il titolo** e cerca un eventuale duplicato in repository. In caso di omonimia, non assegnare d’ufficio un compositore o un’opera a una grafica non ancora identificata.
2. **Usa un SVG approvato come riferimento visivo.** Se generi più disegni insieme, chiedi una sola fila di 2–4 mini-locandine con spazi bianchi tra una e l’altra, così puoi separarle senza tagliare sagoma, testo o fascia. La tavola è un file di lavoro, non un asset da pubblicare.
3. **Esporta un file SVG autonomo per opera, nella radice della repo.** Il formato in uso incorpora un PNG senza perdita dentro l’SVG; non richiede la vettorializzazione dell’illustrazione. Ritaglia la singola locandina e incorpora il PNG come data URI Base64. Niente immagini o font remoti, script o risorse esterne. Parti da un disegno vicino alle proporzioni finali per evitare deformazioni in esportazione.
4. **Nomina il file** in minuscolo ASCII, con trattini tra le parole e senza punteggiatura; mantieni le grafie corrette nel disegno e nel titolo accessibile. Esempi: `pelleas-et-melisande.svg`, `l-olandese-volante.svg`, `mitridate-re-di-ponto.svg`.

Esempio di richiesta per la generazione, da adattare all’opera:

> Segui il badge Opera+ allegato: mini-locandina verticale 366 × 552, angoli stondati, marchio OPERA+ con filetti, titolo «[TITOLO ESATTO]» in serif stretto avorio, [SIMBOLO DELL’OPERA] a grandi campiture su fondo [COLORE]. In basso, fascia avorio incassata con bordino scuro visibile e la sola dicitura CORSO COMPLETATO.

### Struttura SVG

Sostituisci `TITOLO` e `DATI_PNG_BASE64` prima di salvare. I quattro angoli fuori dalla sagoma restano trasparenti.

```svg
<svg xmlns="http://www.w3.org/2000/svg"
     xmlns:xlink="http://www.w3.org/1999/xlink"
     width="366" height="552" viewBox="0 0 366 552"
     role="img" aria-labelledby="badge-title">
  <title id="badge-title">Opera+ · TITOLO · Corso completato</title>
  <defs>
    <clipPath id="badge-outline" clipPathUnits="userSpaceOnUse">
      <rect x="0" y="0" width="366" height="552" rx="18"/>
    </clipPath>
  </defs>
  <image x="0" y="0" width="366" height="552"
         preserveAspectRatio="none" clip-path="url(#badge-outline)"
         xlink:href="data:image/png;base64,DATI_PNG_BASE64"/>
</svg>
```

## Verifica prima di pubblicare

- [ ] Aprire l’SVG renderizzato e confrontarlo fianco a fianco con uno dei riferimenti, su sfondo chiaro e scuro: controllare sagoma, bordino e fascia inferiore.
- [ ] Leggere **il titolo e la dicitura nel disegno**, non solo nei metadati. Verificare che il titolo resti leggibile anche a circa **96 px di larghezza** e che non tocchi i bordi.
- [ ] Verificare XML, dimensioni, `viewBox`, titolo accessibile, validità del PNG incorporato e assenza di dipendenze esterne.
- [ ] Salvo richiesta esplicita, il commit contiene **solo gli SVG nuovi**. Non ridisegnare, rinominare o sostituire i badge già approvati. Se si correggono solo i bordi di un badge, conservare disegno e titolo senza rigenerarli.
- [ ] Dopo la pubblicazione, verificare su `main` che siano presenti tutti i file richiesti e che il diff non contenga modifiche inattese.
