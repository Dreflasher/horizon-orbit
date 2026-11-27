# Horizon Orbit
Lokaal Obsidian-dashboard voor de dagversie van Project Horizon. De bestaande Horizon-bot levert de gegevens. De plug-in leest op macOS het lokale horizon-status.json en bevat de animaties. De drie releasebestanden volstaan voor BRAT.

## Eenmalige publicatie
Zet de inhoud van deze map in de hoofdmap van een aparte GitHub-repository, inclusief de verborgen map .github. Bij de eerste push van manifest.json op de standaardbranch maakt GitHub Actions de release aan als Actions is ingeschakeld. Voor handmatig publiceren kun je in GitHub een release met tag 1.1.0 maken en main.js, manifest.json en styles.css als drie afzonderlijke bijlagen toevoegen. Controleer de drie bestanden onder Releases.

## Installatie
Installeer BRAT in Obsidian via Communityplugins en voeg de URL van deze GitHub-repository toe met Add beta plugin. Kies de meest recente versie en activeer de updatecontrole bij opstarten. Voor een privérepository moet BRAT leesrechten krijgen. De plug-in-ID horizon-orbit blijft dezelfde als bij de lokale installatie.

## Volgende release
Wijzig de bestanden, verhoog de versie in manifest.json en push de wijzigingen samen naar de standaardbranch. De workflow maakt één nieuwe release voor de nieuwe versie. BRAT kan die versie vervolgens installeren.
