# Audit v74 — Dečje priče na latinici

- Verzija je zasnovana na v73.
- Srpski naslovi, tekstovi i nazivi tematskih grupa u svih 7 dečjih materijala prebačeni su sa ćirilice na srpsku latinicu.
- Naziv izdanja u odeljku promenjen je iz „Dan prvi“ u „Krcko — decembar“.
- Pitanja i ponuđeni odgovori za proveru razumevanja sada su na srpskoj latinici.
- Napomene o izvoru za dečje materijale prikazane su na srpskom jeziku latinicom.
- Ruski prevodi u karticama ostaju ruski, jer služe kao pomoć pri učenju.
- Postojeća struktura podataka `TEXTS`, kategorija `children`, čitaonica i sistem klikabilnih reči nisu menjani.

## Provere
- `node --check app.js` — prošao.
- Svih 7 dečjih naslova, tekstova i tematskih oznaka provereno je na preostala ćirilična slova — nisu pronađena.
- Proverena je sintaksa JSON niza `TEXTS`.
- Potrebno je još testirati klikabilne reči, čuvanje reči i prikaz na mobilnom telefonu u pregledaču.
