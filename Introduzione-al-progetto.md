<a href="https://www.annif.org/">Annif</a> è un software sviluppato dalla Biblioteca Nazionale di Finlandia per l'indicizzazione semantica automatica di testi.
<br>Annif permette di addestrare algoritmi di Machine Learning e Intelligenza Artificiale a suggerire termini di soggetto espressi secondo un vocabolario controllato: basandosi sui modelli impiegati per l’addestramento, gli algoritmi eseguono una ricerca tra i casi ritenuti semanticamente simili e suggeriscono un risultato analogo a quello attribuito da agente umano. Per il loro addestramento gli algoritmi necessitano di grandi quantità di dati, in questo caso di una gran quantità di testi classificati per mezzo di un linguaggio formale, oltre al vocabolario utilizzato per l’individuazione dei soggetti. 
<br>L’addestramento di Annif è stato già eseguito per le lingue finlandese, svedese, inglese, tedesco e olandese.
<br>Gli obiettivi del progetto Annif-BNCF condotto, a partire dal 2022, dalla <a href="https://www.bncf.firenze.sbn.it/">Biblioteca Nazionale Centrale di Firenze</a>, sono stati quello di comprendere il funzionamento degli algoritmi supportati da Annif, grazie ad una sorta di pre-training di Annif, per valutare quali restituiscano i risultati considerati più vicini ai risultati attesi per i testi in lingua italiana e quello di mettere a disposizione un’interfaccia utente prototipale tramite web browser ed API.
<br>La sperimentazione è stata condotta da <a href="https://github.com/logo94">Lorenzo Gobbo</a>.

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

<br>Per informazioni è possibile contattare la responsabile del progetto <a href="https://github.com/chiarastorti85">Chiara Storti</a>.Welcome to the Annif-Bncf wiki!
