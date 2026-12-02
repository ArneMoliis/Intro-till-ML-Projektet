# Modellkort: Blir spelet en hit?

Arne Moliis, december 2026.

## Användning

Pixel Harbor får hundratals spelidéer per år men kan bara finansiera några. Modellen hjälper dem att välja vilka idéer de ska titta närmare på. För ett nytt spel visar den hur sannolikt det är att spelet blir en hit, omdömet LOVANDE eller REKOMMENDERAS INTE, ungefär hur många positiva recensioner spelet kan få och vilka befintliga spel det liknar.

Modellen ska **inte** användas för att ensam bestämma vilka spel som får pengar, för att bedöma utvecklare som personer, för spel som inte släpps på Steam eller för att förutspå försäljning och vinst.

## Data

Steam Games Dataset (FronkonGames, Hugging Face): spel som släpptes på Steam 2006–2024, utan program och spel utan genre. Recensionerna räknades 2025. Ett spel är en **hit** om det hör till de 25 % med flest positiva recensioner bland spelen från samma år, eftersom äldre spel har haft längre tid på sig att få recensioner.

Modellen använder bara det som är känt före lanseringen: pris, åldersgräns, plattformar, genrer, kategorier, språk och butikstexten. Recensioner, speltid, antal ägare, spelarnas taggar och kategorin Steam Trading Cards (som Steam ger först när ett spel har sålt bra) används inte.

## Resultat

- **Klassificerare:** Precision **0.92**, recall **0.174**, F1 **0.293** och tröskelvärdet **0.83**.
- **Framtidstest** Precision **0.826**, recall **0.18** , F1 **0.296** och tröskelvärdet **0.83**.
- **Recensioner:** R² **0.343** och MAE **1.523** på log-skalan.

## Begränsningar

- Modellen vet bara det som står på butikssidan. Den vet inte om spelet är roligt, hur bra marknadsföringen blir, om streamers tar upp det eller vad konkurrenterna släpper.
- Den har lärt sig av spel från 2006–2024. Det som gör ett spel populärt kan ändras.
- Kända serier och virala överraskningar underskattas, och helt nya typer av spel som inte finns i datat bedöms dåligt.
- Positiva recensioner är inte samma sak som försäljning eller vinst.

## Etik

- Modellen gynnar påkostade spel: många språk, röster på flera språk, stöd för Mac och en extern utgivare kostar pengar. Små studior och utvecklare från mindre språkområden kan därför få en lägre sannolikhet även om idén är bra.
- Om Pixel Harbor bara finansierar det som modellen tycker om får de aldrig veta om de andra idéerna hade lyckats, och modellen kan förstärka gamla mönster.
- Modellen är ett stöd, inte ett beslut. Människor på Pixel Harbor läser hela idén, pratar med utvecklarna och fattar beslutet.
