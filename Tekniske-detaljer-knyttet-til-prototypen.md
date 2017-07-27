*Prototypen* henviser til prosjekt- og aktørsidene. På denne siden nevnes diverse tekniske detaljer og "gotchas" som kan være nyttig å vite for nye utviklere hos Ovase.

# Generell sikkerhet

Ovase.no tar i bruk en del sikkerhetstiltak:
* Passord er (selvfølgelig) kryptert.
* Skjemaer (forms) blir sendt med en POST-forespørsel som inneholder en CSRF-token.
* Felter hvor brukere kan skrive WYSIWYG-tekst (vha. CKEditor) blir rensket med HTML Purifier for å unngå XSS.

Ovase.no mangler noen sikkerhetstiltak:
* Generell https på nettsidene
* Kryptering av utsendte e-poster

# Bildeopplasting

Når brukere oppretter objekter som inneholder bilder (prosjekter, person-profiler, ...) blir disse bildene lastet opp til Ovase sin [Cloudinary](http://cloudinary.com/)-konto. I databasen lagres URL-en til det opplastede bildet. Dette fungerer bra, men foreløpig har det ikke blitt implementert en måte å slette disse bildene (Cloudinary sitt API støtter sletting av bilder). Det betyr at selv om en bruker for eksempel sletter et prosjekt, vil bildene fra prosjektet fortsatt eksistere hos Cloudinary og ta opp plass. En gratis-konto hos Cloudinary gir 2GB lagring. Et annet problem er at utviklermiljøet også bruker Cloudinary, med samme konto som produksjonsmiljøet.

# 