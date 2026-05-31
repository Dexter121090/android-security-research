# 📊 Baseline de sécurité — État initial du Tecno Camon 20 Pro 5G

> Document de référence établi **avant** toute mesure de renforcement.

---

## Terminal étudié

| Attribut | Valeur |
|---|---|
| Modèle | Tecno Camon 20 Pro 5G |
| Système | Android 13 |
| Surcouche | HiOS 13 |
| Segment | Milieu de gamme |

---

## Indicateurs de sécurité initiaux

| Indicateur | État initial |
|---|---|
| SELinux | Mode PERMISSIF |
| Verified Boot | Désactivé |
| Sideload (sources inconnues) | Activé par défaut |
| Google Play Protect | Désactivé |
| Mises à jour de sécurité | Retard ~3 mois |
| Permissions apps préinstallées | Implicites / Accès total |

---

## Résultats des scénarios d'attaque (avant renforcement)

| Scénario | Type | Taux de succès | Temps de compromission |
|---|---|---|---|
| S1 — Phishing SMS | Ingénierie sociale | 95 % | < 60 secondes |
| S2 — APK malveillant | Malware | 95 % | — |
| S3 — Wi-Fi MITM | Réseau | 88 % | 12 secondes |
| S4 — Firmware CVE | Système | 75 % | 90 secondes |
| **Moyenne globale** | | **89,5 %** | |

---

## Analyse des vulnérabilités OWASP Mobile Top 10 (2024)

Les résultats de l'état initial ont été cartographiés selon le référentiel OWASP Mobile Top 10 (2024) et la matrice de risques NIST SP 800-30.

Voir le mémoire complet (`docs/memoire_M2.pdf`) — Chapitre 8 et 9 pour le détail des méthodes de mesure et le protocole standardisé.
