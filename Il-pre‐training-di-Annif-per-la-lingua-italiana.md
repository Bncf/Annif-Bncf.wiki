Per l’addestramento degli algoritmi sono stati scelti il <a href="https://thes.bncf.firenze.sbn.it/">Thesaurus del Nuovo soggettario di Firenze</a> come vocabolario di riferimento e un corpus di documenti formato dai titoli e relativi soggetti estratti dal catalogo della Bibliografia Nazionale Italiana (2018-2022). 
Per favorire la comprensione del funzionamento di Annif, la sua scalabilità e per valutare l’adeguatezza del corpus utilizzato per l’addestramento degli algoritmi, la sperimentazione è stata suddivisa in quattro fasi, distinte sulla base del materiale utilizzato per l’addestramento:
<ul>
 <li>Fase 1 - Parole chiave: utilizzo come vocabolario di riferimento e addestramento degli algoritmi per mezzo di parole chiave; l’obiettivo di questa fase è stato testare e comparare l’efficacia di tutti gli algoritmi;</li>
 <li>Fase 2 - Parole chiave + nomi: inclusione di liste di autorità esterne quali VIAF, GeoNames e Wikidata all’interno del Thesaurus BNCF e addestramento degli algoritmi per parole chiave: l’obiettivo di questa fase è stato costituire un vocabolario in grado di includere tutti i termini utilizzati per classificare il corpus di addestramento;</li>
 <li>Fase 3 - Titoli + abstract: addestramento degli algoritmi tramite titoli e abstract e modifica dei parametri dei singoli algoritmi al fine di ottenere i risultati più congrui possibile con i soggetti classificati da agente umano;</li> 
 <li>Fase 4 - WEB UI: l’obiettivo di questa fase è stato rendere operativa l’interfaccia web, quindi definire utilizzo e presentazione dei risultati per gli algoritmi più performanti.</li>
<br>Il corpus di addestramento, per ogni fase della sperimentazione, è stato suddiviso in cartelle di grandezza diversa:
<ul>
<li>Fase 1: cento titoli classificati per soggetto, solo parole chiave (kw1-100); mille titoli classificati per soggetto, solo parole chiave (kw1-1000); diecimila titoli classificati per soggetto, solo parole chiave (kw1-10000);
<li>Fase 2: trentamila titoli classificati per soggetto inclusi nomi di entità (kwn30000);
<li>Fase 3: trentamila titoli classificati per soggetto inclusi nomi di entità (kwn30000); trentamila titoli + abstract classificati per soggetto inclusi nomi di entità (abs30000);
<li>Fase 4: unione dei corpora utilizzati per le diverse fasi (BNI_2018-2022), include abs30000 e il corpus di valutazione composto da 150 titoli (eval-abs).
</ul>
  
<br>L’utilizzo di corpora di grandezza diversa è stato utile per comprendere come il numero di documenti influisca sul risultato finale e per poter quantificare e calcolare il potenziale di miglioramento dei singoli algoritmi. 

<strong>Nella <a href="https://github.com/Bncf/Annif-Bncf">pagina di progetto</a> sono disponibili tutti i corpora di dati utilizzati per l'addestramento e i risultati delle diverse fasi sperimentali.</strong>

<strong>L'interfaccia web di Anni-BNCF è disponibile all'indirizzo http://annif.bncf.firenze.sbn.it/</strong>


