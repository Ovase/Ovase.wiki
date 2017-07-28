Denne siden omtaler diverse nyttige detaljer knyttet til Ovase.no sin(e) server(e)/tjener(e). Merk at dette er kunnskap som fort blir utdatert, og som egentlig ikke trenger å være på GitHub, men for å samle relatert kunnskap på samme sted gjør vi det (foreløpig) likevel.

# Tjeneren

Vi bruker Amazon AWS. Ovase.no kjører på en enkel node av typen EC2 t2.micro.

# Epost

Vanligvis blir e-poster sendt direkte fra AWS-servere fanget i spam-filtre fordi en del av Amazon sin IP-er er svartelistet, og fordi de ikke har *reverse DNS*. I tillegg struper Amazon utsendelse av e-post på nettverksnivå, og man kan da ikke regne med at alle e-poster blir sendt ut.

Dette har vi ordnet ved å sette opp reverse DNS, SPF (Sender Policy Framework), og vi har forespurt Amazon om å oppheve e-post-kvotene våre. E-poster sendes ved å bruke `sendmail`-kommandoen. I bakkant er det programmet Postfix som kjører når man bruker `sendmail`-kommandoen.

# Annet

Vår type server har vanligvis ikke swap-minne, men dette har vi installert for å forhindre at serveren går tom for minne i visse sjelden situasjoner. Dette ble gjort ved å følge [denne guiden](http://www.the-tech-tutorial.com/adding-swap-to-any-ec2-instance/).