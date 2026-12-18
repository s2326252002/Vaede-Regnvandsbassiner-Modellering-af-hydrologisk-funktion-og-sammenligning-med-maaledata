# Python-kode til bachelorprojektet: Våde RegnvandsbassinerModellering af hydrologisk funktion og sammenligning med måledata

Mappen indeholder to notebooks med Python-koden til projektet om vandbalancen i regnvandsbassinet.

| Fil | Indhold |
|---|---|
| `bachelor_Qh.ipynb` | Den originale notebook med alle beregninger, test og tidligere versioner af analyserne. |
| `bachelor_Qh_rapportkode_beskrivelser.ipynb` | En organiseret udgave med kun den kode, der laver figurer, tabeller og tal i rapporten. |

Skal man genskabe rapportens resultater, er det den organiserede notebook, man skal bruge. Den originale notebook er med for at vise hele arbejdsprocessen.

## Hvad er ændret i den organiserede notebook

Beregningerne er **ikke ændret**. Kodecellerne er kopieret fra den originale notebook, og de gemte resultater fra seneste kørsel er bevaret. Den eneste ændring i koden er stierne til data (se nedenfor). Ændringerne er:

**Fjernet**
- Celler, hvis resultater ikke indgår i rapporten, fx testplots og mellemregninger.
- Den gamle sensitivitetsanalyse med ±10 % ændring af parametrene, som er erstattet af analysen med usikkerhedsintervaller.
- Celler, der laver det samme som andre celler, fx flere næsten ens versioner af samme figur.
- Figurer lavet til vejledermøder.
- Qh-kurven med fraløbskote 40,28 m, som kun blev brugt som input til SUMBA.
- Alle markdown-celler med noter.

**Flyttet**
- Cellerne er samlet i afsnit, der følger rapportens opbygning: data fra Novafos, volumenkurve, fraløb, import af SUMBA-resultater, modellens flows, målt og modelleret vandstand, sensitivitetsanalyse og fastsættelse af fordampningsrater.
- Afsnittet om modellens flows står før afsnittet om målt og modelleret vandstand, selvom det er omvendt i rapporten. Begge afsnit sætter variablen `KOTE_LINJE`: cellen til figuren med summerede flows pr. måned bruger 40,26 m, og cellen til figuren med målt og modelleret kote bruger 40,25 m. Figuren med vandstand efter parameterændringer bruger den værdi, der sidst blev sat, og den skal være 40,25 m.

**Stier til data**
- I den originale notebook er stierne skrevet fuldt ud til min egen computer (`C:\Users\...\Bachelorprojekt\...`).
- I den organiserede notebook er de gjort relative til en projektmappe. Den sættes i én celle øverst, `PROJEKTMAPPE = os.getcwd()`, som er den mappe, notebooken ligger i.
- Undermapperne og filnavnene er de samme som før.

**Tilføjet**
- En celle øverst, som sætter projektmappen.
- En indholdsfortegnelse øverst med links til hver figur, tabel og tal i rapporten.
- En overskrift og en kort beskrivelse over hver kodecelle. Den siger, hvilken figur, tabel eller hvilket tal cellen laver, eller hvilke andre celler der bruger den. Figurer og tabeller er beskrevet med indhold i stedet for nummer, fx "Figur (Qh-kurve for fraløbet)", da numrene i rapporten kan ændre sig.

## Hjælpeceller

To celler er med, selvom de ikke laver noget til rapporten, fordi andre celler ikke kan køre uden dem:
- **Hjælpecelle til figuren med summerede flows pr. måned:** Figurcellen bruger variablen `ax2`, som oprettes i denne celle.
- **Hjælpecelle til figuren med volumenkurven:** Figurcellen bruger variablen `grupperinger`, som oprettes i denne celle.

## Ikke med i notebooken

Nogle figurer og tabeller i rapporten er lavet i andre programmer, fx Excel, QGIS, ScalgoLive og SUMBA, og er derfor ikke med. Det gælder fx figuren med fordampningsrater, tabellen med vådvolumen og skærmbilleder fra SUMBA.

## Data og opsætning

**Data er ikke med.** Målingerne kommer fra Novafos, og modelresultaterne er eksporteret fra SUMBA. Notebooken viser derfor kun de gemte resultater, indtil data er lagt ind.

Hvis du har fået data, skal de ligge i to mapper ved siden af notebooken, med disse navne:

```
<projektmappe>/
├── bachelor_Qh_rapportkode_beskrivelser.ipynb
├── Data fra Novafos/
│   └── OneDrive_1_2.9.2026/
│       ├── Målinger i bassin og indløb/
│       │   ├── NIR0200-Water Flow l_s-adjusted.csv
│       │   └── NIRBAS2-Water Level-adjusted.csv
│       └── Regn målerne/
│           ├── Lynge Renseanlæg [5607]-Rain intensity-adjusted (1).csv
│           └── NAR0409 Regnmåler 12-Rain intensity-adjusted (1).csv
└── Modellering/
    ├── Bassindimensionering/
    │   ├── volumenkurve_1.xlsx            (tværprofiler fra ScalgoLive)
    │   ├── volumenkurve_2.xlsx
    │   └── volumenkurve_3.xlsx
    ├── Forsøgtilpeter1311/
    │   └── Fordampningsdatamm.csv         (trinmodel med referencefordampning)
    └── Sensitivity analyse/
        ├── NY_Massebalance/               (basismodellen fra SUMBA)
        │   ├── Målt_NY.csv
        │   ├── Model_Qh.csv
        │   ├── Tilløb_NY.csv
        │   ├── Nedbør_NY.csv
        │   ├── Fordampning_Qh.csv
        │   └── Fraløb_Qh.csv
        └── Minmaks_sensitivity/           (kørsler med nedre og øvre grænse)
            ├── Fordampning/       Y1/Y2 vandstand og flow
            ├── Nedbørsflow/       Y1/Y2 vandstand og flow + x1/x2
            ├── Tilløb/            Y1/Y2 vandstand og flow + x1/x2
            ├── Fraløbsflow/       Y1/Y2 vandstand og flow
            ├── Fraløbsbundkote/   Y1/Y2 vandstand og flow
            └── Volumen/           Y1/Y2 vandstand og flow
```

De præcise filnavne i `Minmaks_sensitivity` står i ordbogen `STIER` i cellen "Indlæsning af sensitivitetskørslerne". Cellen udskriver også en liste over filer, den ikke kan finde.

SUMBA-filerne er semikolonseparerede CSV-filer, eksporteret fra SUMBA, med kolonnerne `DateTime` og en værdikolonne.

**Sådan køres notebooken**
1. Læg data som vist ovenfor.
2. Åbn notebooken fra projektmappen, så `os.getcwd()` peger på den. Ligger data et andet sted, så ret kun linjen `PROJEKTMAPPE = ...` i cellen øverst.
3. Kør cellerne oppefra og ned. Rækkefølgen har betydning, fordi senere celler bruger variabler fra tidligere celler.

Notebooken skriver også filer:
- Klargjorte måledata (`...modificeret.csv`) i Novafos-mapperne.
- `Samlet tværprofil.xlsx` i `Modellering/Bassindimensionering`.
- `QH_fraløb.csv` og mappen `figurer/` med alle figurer i projektmappen.

Den originale notebook kan kun køres, hvis stierne i den rettes til ens egen computer.

## Brug af AI

Den organiserede notebook er sat sammen med hjælp fra generativ AI (Claude, Anthropic). AI har valgt hvilke celler der skulle med, og stået for rækkefølgen og beskrivelserne. Beregningerne er ikke ændret af AI. Kun stierne til data er gjort relative. Brugen er også angivet i rapportens AI-deklaration.
