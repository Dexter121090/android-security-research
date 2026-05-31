# 🔐 Analyse et Renforcement de la Sécurité d'un Smartphone Android Réel

> **Mémoire de fin d'études — Master 2 Cybersécurité**  
> Auteur : **Dexter Mekemlong**  
> Formation : Master 2 Administrateur des systèmes réseau, spécialité Cybersécurité  
> École : HEXAGONE / Ecole-It  
> Année académique : 2025-2026  

---

## 📋 Résumé

Ce projet analyse et renforce la sécurité d'un smartphone Android réel — le **Tecno Camon 20 Pro 5G** (Android 13 / HiOS 13) — par une méthodologie expérimentale fondée sur une évaluation comparative **avant / après renforcement**.

Ce terminal représente les smartphones de milieu de gamme massivement déployés dans les marchés émergents, un segment sous-documenté malgré une exposition croissante aux cybermenaces (représentatif de **80 millions d'utilisateurs**).

### 🎯 Résultats clés

| Métrique | Avant renforcement | Après renforcement |
|---|---|---|
| Taux de succès des attaques simulées | **89,5 %** | **2 %** |
| Réduction globale du risque | — | **-97 points** |
| Scénarios testés | 4 | 4 |

> ✅ Amélioration substantielle de la posture de sécurité **sans compromettre l'usage quotidien**.

---

## ❓ Problématique

> *Dans quelle mesure un smartphone Android de milieu de gamme est-il vulnérable aux attaques réelles ? Et surtout, comment renforcer sa sécurité **sans dégrader son expérience utilisateur** de façon inacceptable ?*

### Hypothèses de recherche

- **H1** : L'utilisateur constitue le **maillon faible** de la chaîne de sécurité mobile (méconnaissance des risques d'ingénierie sociale).
- **H2** : Les mesures de durcissement engendrent un impact **mesurable mais acceptable** sur les performances.

---

## 🔬 Méthodologie

Approche **Red Team / Blue Team** fondée sur le hacking éthique, conduite en environnement de laboratoire isolé.

### Les 4 scénarios d'attaque

| # | Scénario | Type d'attaque | Taux de succès initial |
|---|---|---|---|
| S1 | SMS malveillant | Phishing / Ingénierie sociale | 95 % |
| S2 | Application non fiable | Malware / APK malveillant | 95 % |
| S3 | Wi-Fi public piégé | Man-in-the-Middle (MITM) | 88 % |
| S4 | Firmware obsolète | Exploitation de CVE | 75 % |

### Architecture du laboratoire

- Environnement réseau **totalement isolé**
- Virtualisation (snapshots / restauration)
- Outils : Kali Linux, Metasploit Framework, Wireshark
- Référentiels : OWASP Mobile Top 10 (2024), NIST SP 800-30

---

## 🛡️ Vulnérabilités identifiées sur le Tecno Camon 20 Pro 5G

| Vulnérabilité | Impact |
|---|---|
| SELinux en mode **PERMISSIF** | 47 politiques de sécurité non appliquées |
| **Verified Boot désactivé** | Firmware modifiable sans alerte |
| **Sideload activé** par défaut | Installation d'APK non vérifiés possible |
| Mises à jour en **retard** (~3 mois) | CVE connues non corrigées |
| Permissions **implicites** des apps préinstallées | Accès total sans consentement explicite |

---

## ✅ Plan de renforcement (contre-mesures)

### Mesures techniques
- Activation de **SELinux en mode Enforcing**
- Désactivation du **sideload** (sources inconnues)
- Activation de **Google Play Protect**
- Vérification et révocation des permissions excessives
- Activation des mises à jour automatiques

### Mesures organisationnelles
- Sensibilisation aux risques de phishing et d'ingénierie sociale
- Politique de gestion des applications
- Plan de Continuité / Reprise d'Activité (PCA / PRA)

---

## 📁 Structure du dépôt

```
.
├── README.md                  # Ce fichier
├── docs/
│   ├── memoire_M2.pdf         # Mémoire complet (Master 2)
│   └── presentation.pptx     # Soutenance (45 slides)
├── reports/
│   ├── baseline_avant.md      # État initial du terminal
│   ├── resultats_apres.md     # État après renforcement
│   └── matrices_risques.md    # Matrices AVANT / APRÈS
├── scripts/
│   └── README.md              # Outils et commandes utilisés
└── assets/
    └── README.md              # Schémas et captures d'écran
```

---

## 📚 Références & Normes mobilisées

- **OWASP Mobile Top 10** (2024)
- **NIST SP 800-30** — Guide to Risk Assessment
- **Android Open Source Project (AOSP)** — Documentation officielle
- **Kaspersky Security Bulletin** — Rapports 2025
- Metasploit Framework, TryHackMe, Hack The Box

---

## ⚖️ Cadre légal et éthique

Toutes les expérimentations ont été conduites :
- Sur un **terminal personnel**
- Dans un **laboratoire isolé** (aucune infrastructure tierce)
- Dans le respect du cadre légal en vigueur (RGPD, Code pénal informatique)
- Sans collecte ni divulgation de données personnelles

> ⚠️ Ce dépôt est partagé à des fins **éducatives et académiques uniquement**. La reproduction des scénarios d'attaque sur des systèmes tiers est illégale.

---

## 👤 Auteur

**Dexter Mekemlong**  
Master 2 Cybersécurité — HEXAGONE / Ecole-It  
Année 2025-2026  

---

## 📄 Licence

Ce projet est partagé sous licence [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/) — utilisation libre à des fins non commerciales avec attribution.
