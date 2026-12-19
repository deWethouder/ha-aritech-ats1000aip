# Home Assistant integration workflow

**English** · [Nederlands](#nederlands)

Use [GitHub Releases](https://github.com/deWethouder/ha-aritech-ats1000aip/releases) as the changelog. After local tests, publish functional changes through GitHub and let HACS install the released version.

1. Work in this repository. Run `python3 -m unittest discover -s tests -v`. Use the Home Assistant runtime for tests that require it. Record skipped tests and disclose any temporary tests on a running installation.
2. For a functional release, update `custom_components/aritech_ats1000aip/manifest.json`. Test the version intended for publication. Commit and push with a matching `v` tag. Use the existing GitHub Actions workflow via `publish/<tag>` to publish a stable release with brief release notes. Documentation changes can go directly to GitHub without a new HACS version.
3. Verify that the stable release exists on GitHub and the tag points to the tested commit. If installing in Home Assistant, check the version actually running. A GitHub release makes the update available in HACS.
4. Report the locally tested version or commit, the published GitHub release and the active Home Assistant version to the extent verified. Identify any remaining step. Mention temporary local installations while they differ from the release. If publication is delayed, record the tested commit and pending publication step in the associated GitHub issue or pull request.

## Nederlands

# Werkwijze voor de HA-integratie

Gebruik [GitHub Releases](https://github.com/deWethouder/ha-aritech-ats1000aip/releases) als wijzigingslogboek. Publiceer functionele wijzigingen na de lokale tests via GitHub en laat HACS de uitgebrachte versie installeren.

1. Werk in deze repository. Voer de tests uit met `python3 -m unittest discover -s tests -v`. Gebruik voor tests die Home Assistant nodig hebben de HA-runtime. Noteer overgeslagen tests en vermeld het als je de wijziging tijdelijk op een draaiende installatie test.
2. Werk voor een functionele release `custom_components/aritech_ats1000aip/manifest.json` bij. Test de versie die je gaat publiceren. Commit en push de wijziging met een overeenkomende `v`-tag. Gebruik de bestaande GitHub Actions-route via `publish/<tag>` om de stabiele release met korte release notes te publiceren. Documentatiewijzigingen kunnen rechtstreeks naar GitHub zonder nieuwe HACS-versie.
3. Controleer op GitHub dat de stabiele release bestaat en de tag naar de geteste commit wijst. Controleer de daadwerkelijk actieve versie als je ook in Home Assistant installeert. Een GitHub-release maakt een update beschikbaar in HACS.
4. Rapporteer bij afronding welke versie of commit lokaal is getest, welke GitHub-release is gepubliceerd en welke versie Home Assistant actief draait voor zover geverifieerd. Als iets nog openstaat, benoem die stap expliciet. Vermeld een tijdelijke lokale installatie zolang die afwijkt van de release. Als de publicatie wordt uitgesteld, leg de geteste commit en de open publicatiestap vast bij het bijbehorende GitHub-issue of de pull request.
