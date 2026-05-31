# 🔧 Outils et environnement technique

> Référence des outils utilisés dans le cadre expérimental.  
> ⚠️ Ces informations sont partagées à des fins **éducatives uniquement**.

---

## Environnement de laboratoire

| Composant | Détail |
|---|---|
| Système d'attaque | Kali Linux (VM isolée) |
| Framework d'exploitation | Metasploit Framework |
| Analyse réseau | Wireshark |
| Plateforme d'entraînement | TryHackMe / Hack The Box |
| Isolation | Réseau virtuel sans accès Internet |
| Sauvegarde | Snapshots VM (restauration propre entre chaque test) |

---

## Commandes ADB utiles (diagnostic Android)

```bash
# Vérifier l'état de SELinux
adb shell getenforce

# Lister les politiques SELinux actives
adb shell sestatus

# Vérifier l'état du Verified Boot
adb shell getprop ro.boot.verifiedbootstate

# Lister les applications installées et leurs permissions
adb shell pm list packages
adb shell dumpsys package <package_name>

# Vérifier les mises à jour de sécurité
adb shell getprop ro.build.version.security_patch

# Lister les services actifs
adb shell dumpsys activity services
```

---

## Outils de durcissement (contre-mesures)

```bash
# Désactiver le sideload via ADB
adb shell settings put global install_non_market_apps 0

# Activer Google Play Protect
# Via l'interface : Play Store → Paramètres → Play Protect → Activer

# Forcer une mise à jour de sécurité
adb shell pm install-existing com.google.android.gms
```

---

## Référentiels utilisés

- [OWASP Mobile Security Testing Guide (MSTG)](https://owasp.org/www-project-mobile-app-security/)
- [NIST SP 800-30 — Guide to Risk Assessment](https://csrc.nist.gov/publications/detail/sp/800-30/rev-1/final)
- [Android Security Bulletins](https://source.android.com/docs/security/bulletin)
- [CVE Details — Android](https://www.cvedetails.com/vendor/1224/Google.html)

---

> Pour le détail complet de la méthodologie, voir `docs/memoire_M2.pdf` — Chapitres 4 et 5.
