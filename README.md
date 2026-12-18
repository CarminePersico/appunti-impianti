# Appunti di Impianti di Elaborazione

Appunti del corso di **Impianti di Elaborazione**, Laurea Magistrale in Ingegneria Informatica, Università degli Studi di Napoli Federico II, a.a. 2026/2027.

Coprono tutto il corso, lezione per lezione: valutazione delle prestazioni, statistica, teoria delle code, design of experiments, dependability e sicurezza. In fondo c'è un esempio di prova d'esame.

**[Leggi o scarica il PDF](main.pdf)**

> [!WARNING]
> Sono appunti di uno studente, non materiale ufficiale del corso, e possono contenere errori. Anche alcuni esercizi sono svolti da me: confrontateli con le slide e con quanto detto a lezione.

## Contenuti

### Prestazioni e statistica

| Lezione | Argomenti |
|:---:|---|
| 1 e 2 | Valutazione dei sistemi, errori comuni, tecniche, metriche, fairness index |
| 3 | Workload, indici di tendenza centrale e di dispersione, PCA, piano di test in JMeter |
| 4 | Clustering: metodi gerarchici e criteri di linkage |
| 5 | Interpretazione del clustering, introduzione ai modelli di Markov, PCA e clustering in JMP |
| 6 | Distribuzione normale, Q-Q plot, campione e popolazione, intervalli di confidenza |
| 7 | Numerosità campionaria, test di ipotesi, errori di tipo I e II, potenza |
| 8 | t-test, confronti multipli, introduzione alla regressione |
| 9 | Laboratorio: workload characterization di un web server, data validation, test in MATLAB |
| 10 | Regressione: verifica delle assunzioni, regressione non parametrica, multipla e curvilinea |

### Teoria delle code

| Lezione | Argomenti |
|:---:|---|
| 11 | Legge di Little, catene di Markov (DTMC e CTMC), processi di nascita e morte, M/M/1, PASTA |
| 12 | M/M/m, capacità finita, formula di Erlang B, popolazione finita, M/G/1 e Pollaczek–Khinchin |
| 13 | Reti di code: Burke, Jackson, Gordon–Newell, MVA |

### Design of experiments e benchmark

| Lezione | Argomenti |
|:---:|---|
| 14 | Design 2^k, 2^k con repliche, 2^(k−p) frazionario, confounding |
| 15 | Esperimenti a uno e due fattori, ANOVA e F-test |
| 16 | Blocking, ipotesi dell'ANOVA, design completo in JMP, elaborato DoE sul web server |
| 17 | Benchmark, confronto tra due macchine, rilevazione dei trend (Mann–Kendall, Theil–Sen) |

### Dependability e sicurezza

| Lezione | Argomenti |
|:---:|---|
| 18 | Guasti, errori e fallimenti; reliability, availability e altri attributi |
| 19 | Software fault tolerance, cloud computing |
| 20 | Ridondanza, RBD, TMR, coverage |
| 21 | Introduzione alla cybersecurity: CIA, vulnerabilità, CVE, CVSS, CWE, Stuxnet |
| 22 | Fault tree, FMEA, safety standard e certificazione |
| 23 | Field Failure Data Analysis (FFDA) |
| 24 | Esercitazione FFDA sui log di Mercury e BlueGene/L |

### Esempio di prova d'esame

Com'è fatta la prova, con tracce di esempio e indicazioni. Non ci sono gli svolgimenti completi.

## Come leggerli

I riquadri colorati indicano il tipo di contenuto:

| Riquadro | Colore | Contenuto |
|---|---|---|
| Definizione | blu | concetti e terminologia |
| Proprietà | rosso | teoremi, formule e risultati importanti |
| Esempio | verde | esempi numerici ed esercizi |
| Nota | ocra | punti da ricordare per l'esame ed errori comuni |

## Compilare il PDF

Serve solo se volete modificare gli appunti. Su Ubuntu, Debian o WSL:

```bash
sudo apt install latexmk texlive-latex-extra texlive-lang-italian
latexmk -pdf main.tex
```

Il testo è in `main.tex`, le figure sono nella cartella `immagini/`.

## Segnalare un errore

Aprite una [issue](../../issues) con la lezione, la pagina del PDF e la correzione proposta. Se sapete usare LaTeX, va benissimo anche una pull request.
