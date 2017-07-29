Et skreddersydd system for prosjekter og aktører (virksomheter og personer) ble påbegynt i NTNU-faget Kundestyrt prosjekt høsten 2016. En studentgruppe utviklet da en tidlig prototype av dette systemet, og dette systemet har derfor ofte blitt omtalt som "prototypen" innad i arbeidsgruppa til Ovase.no. Sommeren 2017 ble systemet videreutviklet av Peder V. Langdal. I skrivende stund er planen at en beta-utgave skal være klar i løpet av september 2017. Systemet er langt på vei klart til å kunne omtales som beta, men det er fortsatt mye som kan utbedres i dette systemet.

# Kort om teknologien

Systemet bygger på [Symfony](https://symfony.com/), et PHP-rammeverk for web-utvikling. Symfony legger til rette for Model-View-Controller-mønsteret (MVC). På serveren eksisterer domene-spesifikke modell-klasser som *Project*, *Person*, og *Actor*. Brukere sender forespørsler til kontrollere, som svarer med å sende tilbake et *view*. Videre brukes en MySQL-database for persistens, og Postfix brukes for å sende ut e-post.

# Greit å vite

## Skjemaer som går over flere sider

Symfony har god støtte for å opprette skjemaer (forms), men gir lite hjelp om man vil ha et skjema som går over flere sider. Vi bruker et flersidig skjema når personer oppretter eller redigerer prosjekter. Dette har vi implementert ved hjelp av [CraueFormFlowBundle](https://github.com/craue/CraueFormFlowBundle).

## Styling/CSS

Disse sidene bruker [FontAwesome](http://fontawesome.io/) til å vise ulike ikoner, og [Tachyons.io](http://tachyons.io/) som hjelp til å style siden. Tachyons er et CSS-rammeverk som definerer en rekke gjenbrukbare "CSS-atomer" som gjør det enklere å style nye sider. Disse atomene er langt mer grunnleggende enn de komponentene man finner i for eksempel Bootstrap, og dermed unngår vi at siden ser ut som alle andre Boostrap-sider.