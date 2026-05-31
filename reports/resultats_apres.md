# ✅ Résultats après renforcement — Évaluation comparative

> Résultats obtenus **après** mise en œuvre du plan de durcissement complet.

---

## Indicateurs de sécurité après renforcement

| Indicateur | Avant | Après |
|---|---|---|
| SELinux | Mode PERMISSIF | Mode ENFORCING ✅ |
| Verified Boot | Désactivé | Activé ✅ |
| Sideload (sources inconnues) | Activé | Désactivé ✅ |
| Google Play Protect | Désactivé | Activé + Amélioration détection ✅ |
| Mises à jour de sécurité | Retard ~3 mois | Automatiques ✅ |
| Permissions apps | Implicites | Révisées et restreintes ✅ |

---

## Résultats comparatifs des scénarios d'attaque

| Scénario | Taux avant | Taux après | Réduction |
|---|---|---|---|
| S1 — Phishing SMS | 95 % | ~2 % | **-93 pts** |
| S2 — APK malveillant | 95 % | ~2 % | **-93 pts** |
| S3 — Wi-Fi MITM | 88 % | ~2 % | **-86 pts** |
| S4 — Firmware CVE | 75 % | ~2 % | **-73 pts** |
| **Moyenne globale** | **89,5 %** | **2 %** | **-97 pts** |

---

## Validation des hypothèses

- ✅ **H1 validée** : L'utilisateur constitue bien le maillon faible (scénarios S1 et S2 : taux initiaux de 95 %)
- ✅ **H2 validée** : Les mesures de durcissement ont un impact mesurable sur les performances, mais **acceptable** — l'expérience utilisateur reste préservée

---

## Conclusion

Une amélioration de **+97 points** sur le taux de résistance aux attaques a été obtenue sans dégrader l'usage quotidien du terminal.

Ce cadre méthodologique est **reproductible** et applicable à d'autres smartphones Android de milieu de gamme.

Voir le mémoire complet (`docs/memoire_M2.pdf`) — Chapitre 9 et 10 pour le détail des résultats et contre-mesures.
