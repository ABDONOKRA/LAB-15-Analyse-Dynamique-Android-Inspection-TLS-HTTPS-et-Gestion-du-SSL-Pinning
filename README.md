# 🔐 LAB 15 — Analyse Dynamique Android : Interception TLS/HTTPS & Bypass SSL Pinning

---

## 🧾 Informations générales

| Champ | Détail |
|-------|--------|
| Application cible | InsecureBankv2 (`com.android.insecurebankv2`) |
| Outils principaux | Frida + Burp Suite |
| Type d'analyse | Analyse dynamique — interception réseau |
| Environnement | Windows 11 + Émulateur Android |

---

## 🎯 Objectif

Ce lab couvre les techniques suivantes :

- Intercepter le trafic HTTPS d'une application Android via un proxy
- Configurer **Burp Suite** comme proxy d'interception
- Installer un certificat CA personnalisé sur l'émulateur
- Contourner le **SSL Pinning** avec un script Frida
- Analyser les requêtes API déchiffrées dans Burp

---

## 🧰 Environnement de travail

| Composant | Détail |
|-----------|--------|
| Système hôte | Windows 11 |
| Émulateur | Android Emulator (ADB) |
| Proxy | Burp Suite |
| Instrumentation | Frida |
| Communication | ADB (Android Debug Bridge) |
| Cible | InsecureBankv2 |

---

## ⚙️ Étape 1 — Configuration du proxy sur l'émulateur

Configurer le proxy Wi-Fi dans les paramètres de l'émulateur :

| Paramètre | Valeur |
|-----------|--------|
| Adresse IP | `10.0.2.2` (loopback hôte depuis l'émulateur) |
| Port | `8080` |

<img width="437" height="888" alt="image" src="https://github.com/user-attachments/assets/46777469-58d4-4e7e-9061-2f95e21fb265" />


---

## 🌐 Étape 2 — Vérification de la connexion à Burp

Accéder depuis le navigateur de l'émulateur :

```
http://10.0.2.2:8080
```

> ✅ Si Burp répond → le proxy est bien configuré

<img width="437" height="888" alt="image" src="https://github.com/user-attachments/assets/309d6de1-9e66-4c19-b959-5b8617682808" />


---

## 📥 Étape 3 — Téléchargement du certificat CA Burp

Depuis l'émulateur, télécharger le certificat Burp :

```
http://10.0.2.2:8080/cert
```

Fichier téléchargé : `cacert.der`

<img width="456" height="438" alt="image" src="https://github.com/user-attachments/assets/79f25f5f-456f-436e-8884-8a5bf5c88787" />


---

## 📲 Étape 4 — Installation du certificat sur l'émulateur

Chemin de navigation dans les paramètres Android :

```
Settings → Security → Encryption & credentials → Install from SD card
```

Sélectionner le fichier `cacert.der` et valider l'installation.

> ⚠️ Cette étape est indispensable pour que Burp puisse déchiffrer le trafic HTTPS

<img width="1664" height="545" alt="image" src="https://github.com/user-attachments/assets/f9cc20c2-f1b0-4652-8037-34a8ac19c589" />


---

## 🧠 Étape 5 — Bypass du SSL Pinning avec Frida

Lancer l'injection du script de bypass SSL universel :

```bash
frida -U -f com.android.insecurebankv2 -l sslpin_bypass_universal.js --no-pause
```

### Fonctionnement du bypass

| Mécanisme ciblé | Action du script |
|-----------------|-----------------|
| `TrustManager` personnalisé | Remplacement par un `TrustManager` permissif |
| `HostnameVerifier` | Retourne `true` pour tous les hôtes |
| `SSLContext` | Réinitialisation avec le certificat Burp |
| Certificat épinglé (pinning) | Hook des méthodes de vérification → toujours validé |



---

## 📡 Étape 6 — Interception du trafic dans Burp Suite

Lancer l'application et effectuer les actions suivantes :

- **Login** avec des identifiants
- **Navigation** dans les fonctionnalités (transfert, relevé…)

> 👉 Toutes les requêtes HTTPS apparaissent en clair dans l'onglet **Proxy → HTTP History** de Burp Suite



---

## ✅ Résultats obtenus

| Étape | Résultat |
|-------|----------|
| Proxy configuré | ✅ Trafic redirigé vers Burp |
| Certificat CA installé | ✅ HTTPS déchiffrable |
| SSL Pinning bypassé via Frida | ✅ Script injecté avec succès |
| Trafic HTTPS intercepté | ✅ Requêtes API visibles en clair |
| Analyse des credentials | ✅ Login/Password visibles dans Burp |

---

## 🚨 Vulnérabilités exposées

### 🔴 Absence de SSL Pinning robuste

InsecureBankv2 ne valide pas l'identité du certificat présenté, permettant une attaque Man-in-the-Middle complète.

### 🔴 Transmission des credentials en clair (applicatif)

Une fois le proxy en place, les identifiants de connexion circulent en clair dans les requêtes POST, visibles directement dans Burp.

### 🔴 Pas de détection de proxy/MITM

L'application ne détecte pas la présence d'un proxy actif ni d'un certificat CA tiers installé sur l'appareil.

---

## 🛡️ Recommandations

**1. Implémenter un SSL Pinning robuste côté natif :**
```java
// Exemple avec OkHttp CertificatePinner
CertificatePinner pinner = new CertificatePinner.Builder()
    .add("api.monserveur.com", "sha256/AAAA...==")
    .build();
```

**2. Détecter la présence d'un proxy réseau :**
```java
String proxyHost = System.getProperty("http.proxyHost");
if (proxyHost != null) { /* bloquer */ }
```

**3. Chiffrer les données sensibles au niveau applicatif** en plus du TLS

**4. Combiner avec une détection root/Frida** pour réduire la surface d'attaque

---

## 🧠 Conclusion

Ce LAB illustre comment un attaquant peut intercepter intégralement le trafic HTTPS d'une application Android mal sécurisée :

| Technique | Difficulté | Impact |
|-----------|-----------|--------|
| Proxy + Certificat CA | 🟢 Facile | Déchiffrement HTTPS |
| Bypass SSL Pinning (Frida) | 🟡 Modéré | Contournement du pinning |
| Lecture des credentials | 🟢 Trivial une fois en place | Compromission compte |

> 👉 Le SSL Pinning seul ne suffit pas — il doit être combiné avec une **détection d'environnement hostile** (root, proxy, Frida) pour offrir une protection efficace.
