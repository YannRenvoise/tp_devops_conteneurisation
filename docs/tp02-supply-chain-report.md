# TP 02 — rapport de chaîne de production logicielle

## Point de départ et livraison

- point de départ : `checkpoint/01-ci` (`fe93f8d2f84a552e08aa93cd7bd8b8fdb25767e5`) ;
- branche de travail : `tp/02-supply-chain` ;
- pull request principale : [#3 — TP 02 - supply chain](https://github.com/YannRenvoise/tp_devops_conteneurisation/pull/3) ;
- correctif GHCR/Cosign : [#8](https://github.com/YannRenvoise/tp_devops_conteneurisation/pull/8) ;
- commit validé sur `main` : `1b78f5c7218b392e11e77248ab71932eb833bbb0`.

## Modèle de risques

| Risque | Impact | Mesure appliquée |
|---|---|---|
| Une action GitHub référencée par un tag majeur change sans revue | Exécution de code arbitraire dans la CI | Actions épinglées par SHA complet, mises à jour par Dependabot |
| Une image de base conserve son tag mais change de contenu | Build non reproductible ou base compromise | Tag lisible combiné à un digest immuable |
| Le tag d'une image applicative bouge après son analyse | Déploiement d'un contenu différent du contenu contrôlé | Signature, SBOM, attestations, vérification et scan portent sur le digest Buildx |
| Une nouvelle dépendance vulnérable entre dans une PR | Vulnérabilité introduite sans visibilité | Dependency Review bloquante pour les vulnérabilités élevées |

La commande `python scripts/course.py supply-chain-policy` contrôle localement
les références mutables interdites.

## Preuves Python

- workflow réussi : [run 48313600350](https://github.com/YannRenvoise/tp_devops_conteneurisation/actions/runs/48313600350) ;
- image : `ghcr.io/yannrenvoise/tp_devops_conteneurisation/pricing-service` ;
- digest : `sha256:409b660932f82ae827b6d6c4ad52c390c4cb1451d0d33631c19d42b01f35f277` ;
- identité Cosign : `https://github.com/YannRenvoise/tp_devops_conteneurisation/.github/workflows/ci-pricing.yml@refs/heads/main` ;
- [attestation de provenance](https://github.com/YannRenvoise/tp_devops_conteneurisation/attestations/78672005) ;
- [attestation du SBOM](https://github.com/YannRenvoise/tp_devops_conteneurisation/attestations/78672066) ;
- artefact : `python-sbom.spdx.json` ;
- exemples du SBOM : composant système `bash 5.2.37-2+b10`, bibliothèque applicative `fastapi 0.162.7` ;
- rapport SARIF : catégorie `trivy-pricing`.

## Preuves Java

- workflow réussi : [run 48313600367](https://github.com/YannRenvoise/tp_devops_conteneurisation/actions/runs/48313600367) ;
- image : `ghcr.io/yannrenvoise/tp_devops_conteneurisation/car-rental-service` ;
- digest : `sha256:12bbdddc82556adffa59f4aff5ae83643e6f463929c3d5c54ac358b931b2c50c` ;
- identité Cosign : `https://github.com/YannRenvoise/tp_devops_conteneurisation/.github/workflows/ci-car-rental.yml@refs/heads/main` ;
- [attestation de provenance](https://github.com/YannRenvoise/tp_devops_conteneurisation/attestations/78672230) ;
- [attestation du SBOM](https://github.com/YannRenvoise/tp_devops_conteneurisation/attestations/78672299) ;
- artefact : `java-sbom.spdx.json` ;
- exemples du SBOM : composant système `bash 5.1-6ubuntu1.1`, bibliothèque applicative `jackson-databind 2.18.1` ;
- rapport SARIF : catégorie `trivy-car-rental`.

## Résultat

Pour les deux images, Cosign a validé la signature keyless, l'identité OIDC du
workflow et le journal de transparence. GitHub a validé les attestations de
provenance et de SBOM. Trivy a analysé exactement le digest signé et attesté.

Les commandes locales `python scripts/course.py verify` et
`python scripts/course.py supply-chain-policy` réussissent. Les huit contrôles
de pull request sont requis par la protection de `main`.
