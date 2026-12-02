# Dokumentation
 
Arne Moliis (jobbar ensam). Kort om hur jag har löst och resonerat i varje milstolpe, och vilka poäng jag förväntar mig.
 
Alla notebooks är fristående. Var och en läser in datat, behåller spelen från 2006–2024, skapar `hit` (de 25 % med flest positiva recensioner bland spelen från samma år) och delar upp datat 60/20/20 med `random_state=42`. Från milstolpe 2 tas program och spel utan genre bort ur varje del efter uppdelningen. Utgivningsåret används aldrig som feature.
 
## Milstolpe 1: Första modellen (`01_features_arne_moliis.ipynb`)
 
Jag valde sju features som är kända före lanseringen och lätt blir tal: pris, antal språk, antal röstspråk, Mac, Linux, om utvecklaren ger ut spelet själv och hur många spel utvecklaren har gjort (räknat bara från träningsdatat). Eftersom jag jobbar ensam jämförde jag den logistiska regressionen med en lat modell som alltid gissar "inte hit". Den lata modellen får hög accuracy men recall 0, så jag jämförde främst recall. Jag tog bort en feature i taget för att se vilka som hjälper, valde modellen med högst recall på valideringsdatat och testade den en gång.
 
## Milstolpe 2: Känn datat (`02_know_the_data.ipynb`)
 
Jag gick igenom alla kolumner och skrev för var och en om den får användas, är läckage eller en gråzon, med en motivering. Recensioner, speltid, ägare, betyg och taggar är läckage. DLC, achievements och paket är gråzoner som jag inte använder. Kategorin Steam Trading Cards är läckage, eftersom Steam ger den först när ett spel har sålt bra. Jag undersökte sambanden med hits bara i träningsdatat. Program och spel utan genre togs bort, och sneda tal fick log-skala. Före/efter-tabellen visar den bästa modellen från milstolpe 1 tränad före och efter rensningen.
 
## Milstolpe 3: Hur många recensioner? (`03_regression.ipynb`)
 
Linjär regression med målvariabeln `np.log1p(positive)`, jämförd med en modell som alltid gissar medelvärdet. Startmodellen använder de bästa features från milstolpe 1–2. Kandidaterna lades till en i taget, de med starkast korrelation först, och behölls bara om R² på valideringsdatat steg med minst 0,003, en gräns jag bestämde i förväg. Jag tittade på de största felen: modellen vet inte om ett spel är roligt, hör till en känd serie eller blir viralt. Den slutliga modellen testades en gång.
 
## Milstolpe 4: Lovande eller inte? (`04_classification.ipynb`)
 
Logistisk regression jämförd med en lat modell, med confusion matrix, precision, recall och F1. Jag antar att Pixel Harbor får cirka 200 idéer per år och kan finansiera cirka 10 (5 %), att ett falskt alarm kostar cirka 200 000 € och att en missad hit kostar cirka 500 000 €. Budgeten är ett absolut krav, så jag valde tröskelvärdet som säger ja till högst 5 % av spelen, även om andra tröskelvärden ger högre F1 eller lägre kostnad. Modellen och tröskelvärdet testades en gång.
 
## Milstolpe 5: Från rådata till svar (`05_pipeline.ipynb`)
 
Jag prövade standardisering, one-hot encoding av lanseringsmånaden och TF-IDF på butikstexten, ett steg i taget. I texten letade jag efter läckord (till exempel *award-winning*, *critically acclaimed*, *GOTY*) som kan ha lagts till efter lanseringen, och tog bort dem. Ord som *sequel* och *remastered* behöll jag, eftersom de är kända före lanseringen. Allt packades i pipelines som ger samma resultat som koden för hand. Med 5-faldig korsvalidering valde jag den enklaste av de modeller som är lika bra som den bästa.
 
## Milstolpe 6: Modellkamp (`06_model_battle.ipynb`)
 
Ett grunt beslutsträd visar vilka kolumner som skiljer hits från andra spel. En tabell med olika djup visar var trädet börjar överanpassa. En random forest söktes fram med `GridSearchCV`, som prövar alla kombinationer av antal träd, djup och minsta antal spel per löv med 5-faldig korsvalidering på tränings- och valideringsdatat. Träden får butikstexten som 0/1-kolumner för de 300 vanligaste orden, eftersom TF-IDF för 20 000 ord gjorde skogarna för långsamma att träna. Logistiska regressionen från milstolpe 5, det bästa trädet och den bästa skogen jämfördes på samma fem delar med F1, och den enklaste av de lika bra vann. Vinnaren fick ett eget tröskelvärde enligt budgeten, testades en gång och fick ett framtidstest (tränad till och med 2022, testad på 2023–2024). Den sparades i `models/hit_model.joblib`, med data, features, inställningar och tröskelvärde i `models/hit_model_info.txt`.
 
## Milstolpe 7: Hur många recensioner? Del 2 (`07_regression_battle.ipynb`)
 
Ett grunt regressionsträd visar sina frågor och vad löven svarar, både på log-skalan och som antal recensioner. Det bästa trädet och den bästa skogen söktes fram med `GridSearchCV`, som prövar alla kombinationer av inställningarna med 5-faldig korsvalidering (`cv=5`) och R² på tränings- och valideringsdatat. De jämfördes med den linjära regressionen från milstolpe 3 på samma fem delar, och den enklaste av de lika bra vann. Vinnaren testades en gång och jämfördes med milstolpe 3 på samma testdata. Den sparades i `models/reviews_model.joblib`, med testets MAE, data, features och inställningar i `models/reviews_model_info.txt`.
 
## Milstolpe 8: Den slutliga notebooken och modellkortet (`08_final.ipynb`, `MODEL_CARD.md`)
 
Överst i notebooken skriver man in ett nytt spel med råa värden. Notebooken laddar klassificeraren och regressorn med `joblib.load`, gör features med samma `add_features` som i träningen och visar sannolikheten för hit, omdömet enligt tröskelvärdet från milstolpe 6, ungefär hur många positiva recensioner spelet kan få (med ett typiskt fel) och de mest liknande spelen i datat. Modellkortet är skrivet för Pixel Harbor, utan ML-ord, och tar upp användning, data, resultat, begränsningar och etik.
 
## Förväntade poäng


| Milstolpe | Poäng | Motivering |
|---|---|---|
| 1 | 8 | Features med motivering, jämförelse med lat modell, en feature i taget, ett test. |
| 2 | 8 | Läckage per kolumn med motivering, samband bara i träningsdatat, rensning efter uppdelningen, före/efter-tabell. |
| 3 | 8 | Baseline, startmodell, en feature i taget med en gräns bestämd i förväg, analys av fel, ett test. |
| 4 | 8 | Precision, recall och F1 mot baseline, motiverade antaganden, tröskelvärde enligt budget, ett test. |
| 5 | 8 | Standardisering, one-hot, TF-IDF utan läckord, pipelines, korsvalidering. |
| 6 | 8 | Rättvis kamp på samma delar, tröskelvärde, test och framtidstest, sparad modell med beskrivning. |
| 7 | 8 | Regressionsträd, sökning, rättvis kamp, test jämfört med milstolpe 3, sparad modell med MAE. |
| 8 | 8 | Notebook som ger svar för ett nytt spel med råa värden, modellkort för Pixel Harbor. |
| **Totalt** | **64** | |
