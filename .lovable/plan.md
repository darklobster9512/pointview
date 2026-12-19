# Bewerbungsdienst: nur die URL ändern

Die Adresse für das Absenden von Bewerbungen wird auf folgende URL geändert:

`https://gyybulqjpzkpgqzlntrj.supabase.co/functions/v1/submit-application`

Branding-ID, vorhandener öffentlicher Zugangsschlüssel, Formular, Meta Pixel und Lead-Ereignis bleiben unverändert.

## Technische Details
In `src/routes/karriere.bewerbung.tsx` ausschließlich den Host in `API_URL` ersetzen. Der Funktionspfad `/functions/v1/submit-application` bleibt bestehen. Anschließend Typprüfung und Änderungsvergleich prüfen.

## Hinweis
Der vorhandene Zugangsschlüssel gehört zu einem anderen Projekt. Mit unverändertem Schlüssel kann die neue Adresse Bewerbungen möglicherweise ablehnen. Eine erfolgreiche Übermittlung ist durch diese reine URL-Änderung nicht garantiert.
