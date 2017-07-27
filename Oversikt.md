Her finnes en overordnet beskrivelse av Ovase.no sine systemer og teknologier.

# Generelt

Ovase.no kjører per i dag på en relativt standard LAMP-stack. Dermed brukes Apache HTTP Server, MySQL, og PHP. Ovase.no kjører på en Amazon EC2-node, og denne noden har ansvar for nesten alle funksjoner: Web-server, database, utsendelse av e-post. Domenet Ovase.no er registrert av domeneshop.no, og domeneshop.no tar seg også av innkommende e-post. I tillegg brukes Google Drive til å lagre diverse *credentials* (brukernavn, passord, m.m.), konfigurasjonsfiler, samt gammel dokumentasjon.

# Framsida og andre statiske sider

Framsida til Ovase.no kjører Pico CMS. Denne kan sees på www.ovase.no. Dette er et minimalt *content management system* som gjør det enkelt å legge ut nyheter på framsida. Artiklene på framsida er Markdown-filer som leses og caches av systemet. Over tid kan det tenkes at Pico CMS fases ut, og at vi heller bruker en enkel, skreddersydd løsning basert på Symfony. Symfony brukes i prosjekt- og aktørdatabasen.

# Prosjekt- og aktørdatabasen

Prosjekt- og aktørdatabasen er et skreddersydd system basert på Symfony. Sidene kan i skrivende stund sees på proto.ovase.no.

# Fagwiki

Fagwikien er en relativt standard installasjon av MediaWiki, som er den samme programvaren som brukes av Wikipedia.