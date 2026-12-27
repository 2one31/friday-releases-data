# Friday Releases – Daten

Öffentliche Release-Listen für die Friday-Releases-Android-App.
`data/releases.json` wird jeden Freitag aktualisiert; die App lädt sie
automatisch und zeigt die neuen Releases mit Cover an.

Enthält nur öffentliche Musik-Releases (Künstler, Titel, Kategorie,
Spotify-Link, Cover-URL) – keine persönlichen Daten.
Cover und Links werden von Spotify bereitgestellt.

Kategorien: Deutschrap, US-Rap, UK-Rap, Türkisch, Pop, R&B.
Zusätzlich enthält die JSON ein Charts-Menü (`charts` mit
`deutschland`, `usa`, `tuerkei`, `uk`, je Top 50 mit Rang, Künstler, Titel,
Spotify-Link und Cover) und `chartsUpdatedAt`.

Seit v8.2 (dataVersion 10) zusätzlich: `nextFriday` + `upcoming[]`
(Sneak „Kommt Freitag“: angekündigte Releases mit Status
confirmed/rumor und Quelle), je Release `releaseDate`,
`popularityScore`, `smallArtist`, `deezerTrackId`/`deezerUrl`
(Hörprobe: Deezer, App löst die ablaufende Preview-URL zur Laufzeit
über die Track-ID auf – keine Preview-URLs speichern).
Pflege im Wochenlauf: Mo–Do Sneak-Ankündigungen in
`data/meta.json` (`nextFriday`, `upcoming`) aktualisieren, Freitag
erschienene Sneaks in die Wochenliste übernehmen und `upcoming`
auf den nächsten Freitag setzen; Enrichment über
`backend/enrich_v82.py` + `backend/apply_v82.py`.
