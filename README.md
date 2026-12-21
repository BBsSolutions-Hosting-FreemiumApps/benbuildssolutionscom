# Ben Builds Solutions

- **Primaire URL:** [benbuildssolutions.com](https://benbuildssolutions.com/).
- **Publicatiemap:** de root (`/`) van de branch `main` op GitHub Pages.
- **Media:** `voorbeeld-animatie.mp4` staat naast `index.html` en wordt relatief geladen, zonder voorloopslash. De introvideo is verwijderd; de hoofdinhoud is meteen zichtbaar.

## Testresultaten

Lokaal getest met Playwright en Chromium 156 op `/` en `/benbuildssolutionscom/`. De externe bestemmingen zijn onderschept: getest is waar de links naartoe navigeren, niet of de externe diensten werken.

| Test | Resultaat |
| --- | --- |
| Contactlinks | WhatsApp en Telegram openen elk het verwachte adres in een nieuw tabblad. |
| Live fallback | De link opent `https://magazine.bbss.to/` bij normale weergave en bij een afspeelfout. Zonder playerinitialisatie opent de magazinekaart ook de live versie. |
| JavaScript uit | De hoofdinhoud en contactlinks zijn direct zichtbaar; de magazinekaart opent rechtstreeks de live versie. |
| Videofout | Een geweigerde `play()` en een HTTP 404 voor de MP4 tonen een zichtbare foutmelding en laten de live-link beschikbaar. Heropenen herstelt de bediening als de bron weer werkt. Oude afwijzingen na sluiten of heropenen tonen geen fout. |
| Tab/toetsenbord | Enter opent de dialoog, spatie pauzeert en Tab en Shift+Tab blijven binnen de dialoog. Bij een fout zijn alleen Sluiten en de live-link bereikbaar met Tab. Escape sluit de dialoog en brengt focus terug naar de magazinekaart. |
| Laden, afspelen en seeken | De relatieve MP4-URL onder `/benbuildssolutionscom/` gaf HTTP 206 (`video/mp4`). De video speelde en pauzeerde; vooruitspoelen werkte met de pijltoets (+5 seconden) en een klik op de voortgangsbalk. |
| Mobiel fullscreen | In Chromium met een touchviewport van 390 × 844 werkte fullscreen in- en uitschakelen. Bij een gesimuleerde videofout bleven de melding, sluitknop en live-link zichtbaar en bruikbaar. Niet getest op een fysiek toestel of in iOS Safari. |