# British Press Editorials: Corpus and Multidimensional Analysis

## Italiano

Questo progetto confronta lo stile linguistico di editoriali e articoli di stampa britannici classificati come *broadsheet* e *tabloid*, nel contesto delle elezioni per la leadership del Partito Conservatore del 2024. La ricerca combina l’analisi multidimensionale di Biber con il clustering gerarchico per esplorare le differenze tra i due sottogeneri e la variabilità tra le singole testate.

## Dati e metodo

Il corpus specialistico in lingua inglese comprende 497 articoli, 417.180 token e dieci testate, divise in cinque broadsheet e cinque tabloid. I testi sono stati reperiti tramite LexisNexis, organizzati con Sketch Engine, ripuliti e annotati con metadati. MAT (Multidimensional Analysis Tagger) è stato usato per analizzare le 67 variabili linguistiche e calcolare i punteggi dimensionali. Lancaster Stats Tools è stato usato per la cluster analysis gerarchica, con distanza Manhattan e metodo di Ward. Alcune frequenze sono state controllate anche con Sketch Engine usando query CQL e regular expressions.

Lo studio considera cinque dimensioni di Biber. Il clustering separa in larga misura broadsheet e tabloid, ma colloca il Daily Express nel gruppo dei broadsheet. I risultati multidimensionali mostrano differenze più contenute, con gli scarti più evidenti nelle dimensioni 4 e 5. Le verifiche contrastive con Sketch Engine confermano alcune tendenze e ne divergono in altri casi: le differenze tra gruppi vanno quindi interpretate insieme alla variabilità interna e al peso delle singole testate.

## Tecnologie e strumenti

- Sketch Engine
- MAT (Multidimensional Analysis Tagger)
- LexisNexis
- Regular expressions e query CQL
- Lancaster Stats Tools

## Materiali del progetto

La cartella di lavoro originale contiene diversi tipi di materiali. Per un portfolio è utile privilegiare risultati riproducibili e figure leggibili:

- `clusters_II.png`: dendrogramma della cluster analysis gerarchica.
- `DIM2-3_istogrammi.xlsx`: dati e istogrammi relativi alle dimensioni 2 e 3.
- `file_Lancaster_2.xlsx`: dataset preparato per Lancaster Stats Tools.
- `medie_FR_gruppo.xlsx - Medie RF.csv`: medie delle frequenze relative delle variabili linguistiche per ciascun gruppo.
- `Statistics_PULITO.csv`: tabella di dati statistici ripulita.
- `wordlist_*.xlsx` e `wordli_*.xlsx`: liste di frequenza e risultati lessicali per variabili e sottocorpora.

## Codici delle testate

| Code | Newspaper |
|---|---|
| `BN` | I |
| `BN_B` | The Independent |
| `BL_A` | The Guardian |
| `BR_A` | The Times |
| `BR_B` | The Daily Telegraph |
| `TN_A` | Daily Star |
| `TL_A` | Daily Mirror |
| `TR_A` | The Sun |
| `TR_B` | Daily Mail |
| `TR_C` | Daily Express

## Legenda dei registri fittizi

| Gruppo | Registro fittizio | Testata giornalistica |
|---|---|---|
| Broadsheet | `News_reportage` | The Guardian |
| Broadsheet | `News_editorials` | I |
| Broadsheet | `News_reviews` | The Independent |
| Broadsheet | `Religion` | The Times |
| Broadsheet | `Skill` | The Daily Telegraph |
| Tabloid | `Popular_lore` | Daily Mirror |
| Tabloid | `Biography` | Daily Star |
| Tabloid | `Misc_government` | The Sun |
| Tabloid | `Academic` | Daily Mail |
| Tabloid | `Fiction_general` | Daily Express

## Collaborazione

Progetto svolto in collaborazione con Elisa Scifo.

## English

This project compares the linguistic style of British press editorials and articles classified as *broadsheet* or *tabloid*, focusing on the 2024 Conservative Party leadership election. It combines Biber’s multidimensional analysis with hierarchical clustering to examine differences between the two subgenres and variation across individual newspapers.

## Data and method

The specialized English-language corpus contains 497 articles, 417,180 tokens, and ten newspapers: five broadsheets and five tabloids. Articles were retrieved through LexisNexis, organized with Sketch Engine, cleaned, and tagged with metadata. MAT (Multidimensional Analysis Tagger) was used to analyze 67 linguistic features and calculate dimension scores. Lancaster Stats Tools was used for hierarchical cluster analysis with Manhattan distance and Ward’s method. Some frequencies were also checked in Sketch Engine using CQL queries and regular expressions.

The project focuses on five of Biber’s dimensions. Clustering largely separates broadsheets from tabloids, while placing the Daily Express in the broadsheet cluster. Multidimensional scores show more limited differences, with the clearest gaps on Dimensions 4 and 5. Contrastive checks in Sketch Engine support some trends and differ on others, so group-level findings should be interpreted alongside within-group variation and the influence of individual newspapers.

## Technologies and tools

- Sketch Engine
- MAT (Multidimensional Analysis Tagger)
- LexisNexis
- Regular expressions and CQL queries
- Lancaster Stats Tools

## Project materials

The original working folder contains several types of material. For a portfolio, prioritize reproducible outputs and readable figures:

- `clusters_II.png`: hierarchical clustering dendrogram.
- `DIM2-3_istogrammi.xlsx`: data and histograms for Dimensions 2 and 3.
- `file_Lancaster_2.xlsx`: dataset prepared for Lancaster Stats Tools.
- `medie_FR_gruppo.xlsx - Medie RF.csv`: mean relative frequencies of linguistic features for each group.
- `Statistics_PULITO.csv`: cleaned statistical data table.
- `wordlist_*.xlsx` and `wordli_*.xlsx`: frequency lists and lexical results for variables and subcorpora.

## Newspaper codes

| Code | Newspaper |
|---|---|
| `BN` | I |
| `BN_B` | The Independent |
| `BL_A` | The Guardian |
| `BR_A` | The Times |
| `BR_B` | The Daily Telegraph |
| `TN_A` | Daily Star |
| `TL_A` | Daily Mirror |
| `TR_A` | The Sun |
| `TR_B` | Daily Mail |
| `TR_C` | Daily Express

## Fictional-register labels

| Group | Fictional register | Newspaper |
|---|---|---|
| Broadsheet | `News_reportage` | The Guardian |
| Broadsheet | `News_editorials` | I |
| Broadsheet | `News_reviews` | The Independent |
| Broadsheet | `Religion` | The Times |
| Broadsheet | `Skill` | The Daily Telegraph |
| Tabloid | `Popular_lore` | Daily Mirror |
| Tabloid | `Biography` | Daily Star |
| Tabloid | `Misc_government` | The Sun |
| Tabloid | `Academic` | Daily Mail |
| Tabloid | `Fiction_general` | Daily Express

## Collaboration

Project developed in collaboration with Elisa Scifo.
