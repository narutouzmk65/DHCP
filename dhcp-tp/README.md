# Configuration d'un serveur DHCP — BTS SIO 1 SISR

> **Auteur :** Reynaud Marlon  
> **Formation :** BTS SIO 1 — Spécialité SISR  
> **Contexte :** Mise en place d'un service DHCP sur Windows Server 2025 pour l'entreprise Gal Cosmetic

---

## Sommaire

- [Mission 1 — Plan d'adressage et IP statique du serveur](#mission-1--plan-dadressage-et-ip-statique-du-serveur)
  - [1.1 Plan d'adressage réseau pour Gal Cosmetic](#11-plan-dadressage-réseau-pour-gal-cosmetic)
  - [1.2 Schéma réseau](#12-schéma-réseau)
  - [1.3 Configuration de l'adresse IP statique du serveur](#13-configuration-de-ladresse-ip-statique-du-serveur)
  - [1.4 Vérification de la prise en compte de l'adresse IP](#14-vérification-de-la-prise-en-compte-de-ladresse-ip)
- [Mission 2 — Installer le rôle DHCP](#mission-2--installer-le-rôle-dhcp)
- [Mission 3 — Créer une étendue](#mission-3--créer-une-étendue)
  - [3.1 Création de l'étendue](#31-création-de-létendue)
  - [3.2 Vérification côté client Windows 11](#32-vérification-côté-client-windows-11)
  - [3.3 Baux d'adresse](#33-baux-dadresse)
  - [3.4 Analyse WireShark](#34-analyse-wireshark)
  - [3.5 Libérer l'adresse IP](#35-libérer-ladresse-ip)
  - [3.6 Renouveler l'adresse IP](#36-renouveler-ladresse-ip)
  - [3.7 Filtre WireShark udp.port==68](#37-filtre-wireshark-udpport68)
  - [3.8 Schéma DORA — échanges DHCP](#38-schéma-dora--échanges-dhcp)
- [Mission 4 — Créer une plage d'exclusion](#mission-4--créer-une-plage-dexclusion)
  - [4.1 Création](#41-création)
  - [4.2 Vérification](#42-vérification)
- [Mission 5 — Créer des réservations d'adresse](#mission-5--créer-des-réservations-dadresse)
- [Mission 6 (Bonus) — Basculement entre deux serveurs DHCP](#mission-6-bonus--basculement-entre-deux-serveurs-dhcp)
  - [Étape 1 — Cloner la VM Windows Server 2025](#étape-1--cloner-la-vm-windows-server-2025)
  - [Étape 2 — Modifier la configuration IP du serveur secondaire](#étape-2--modifier-la-configuration-ip-du-serveur-secondaire)
  - [Étape 3 — Vérifier le rôle DHCP sur le serveur secondaire](#étape-3--vérifier-le-rôle-dhcp-sur-le-serveur-secondaire)
  - [Étape 4 — Configurer le basculement DHCP (Failover)](#étape-4--configurer-le-basculement-dhcp-failover)
  - [Étape 5 — Vérification du basculement](#étape-5--vérification-du-basculement)

---

## Mission 1 — Plan d'adressage et IP statique du serveur

### 1.1 Plan d'adressage réseau pour Gal Cosmetic

**Équipements existants :**

| Catégorie | Quantité |
|-----------|----------|
| PC existants | 85 |
| Nouveaux PC (embauches) | +15 |
| Serveurs | +10 |
| Imprimantes | +5 |
| **Total** | **115 équipements** |

**Choix du réseau :**

| Paramètre | Valeur |
|-----------|--------|
| Classe | C |
| Adresse réseau | `192.168.0.0` |
| Masque | `255.255.255.0` (CIDR `/24`) |
| Nombre d'hôtes disponibles | **254** |

> Le réseau `/24` offre 254 adresses disponibles, ce qui est suffisant pour couvrir les 115 équipements actuels avec de la marge pour les évolutions futures.

---

### 1.2 Schéma réseau

Le schéma ci-dessous illustre l'infrastructure réseau de Gal Cosmetic avec ses différents services (Recherche & Développement, Design & Communication, Marketing, Finance, Ressources Humaines) et la salle serveur hébergeant le serveur DHCP.

![Schéma réseau Gal Cosmetic](images/img-000.png)

---

### 1.3 Configuration de l'adresse IP statique du serveur

Le serveur Windows Server 2025 utilise l'adresse IP `192.168.0.1` configurée en statique dans le réseau `192.168.1.0/24`. La machine virtuelle est configurée en mode **isolé** sur VMware (réseau Host-only ou VMnet personnalisé) pour garantir un environnement sécurisé sans accès Internet.

Par défaut, l'adresse IP est configurée en mode dynamique (DHCP). Il faut la passer en **IP statique** pour qu'elle reste fixe après redémarrage.

**Méthode 1 — Via le menu Démarrer :**

Rechercher `Panneau de configuration` dans la barre de recherche Windows.

![Panneau de configuration - Recherche](images/img-001.png)

![Panneau de configuration - Fenêtre principale](images/img-002.png)

**Méthode 2 — Via la commande Exécuter :**

Appuyer sur `Windows + R`, taper `control` puis valider.

![Boîte de dialogue Exécuter](images/img-003.png)

**Accès aux paramètres réseau :**

Dans le Panneau de configuration, aller dans **Réseau et Internet > Centre Réseau et partage**.

![Centre Réseau et partage](images/img-004.png)

Cliquer sur **Modifier les paramètres de la carte**.

![Menu réseau - options](images/img-005.png)

Faire un **clic droit sur la carte réseau** souhaitée et sélectionner **Propriétés**.

![Clic droit carte réseau - Propriétés](images/img-006.png)

Double-cliquer sur **Protocole Internet version 4 (TCP/IPv4)** pour modifier les paramètres IP.

![Propriétés Ethernet - TCP/IPv4](images/img-007.png)

Sélectionner **Utiliser l'adresse IP suivante** et renseigner la configuration souhaitée.

![Configuration IP statique](images/img-008.png)

> **Note :** Dans ce TP, il n'est pas nécessaire de configurer une adresse DNS ni une passerelle par défaut.

---

### 1.4 Vérification de la prise en compte de l'adresse IP

Après redémarrage, vérifier la configuration avec la commande `ipconfig` dans l'invite de commandes :

```cmd
ipconfig
```

![Résultat ipconfig - IP 192.168.0.1](images/img-009.png)

L'adresse IPv4 affichée doit correspondre à `192.168.0.1` avec le masque `255.255.255.0`.

Il est également possible de vérifier l'adresse IP directement dans le **Gestionnaire de serveur**.

![Gestionnaire de serveur - vérification IP](images/img-010.png)

---

## Mission 2 — Installer le rôle DHCP

Le service DHCP permet d'attribuer automatiquement aux machines les paramètres réseau nécessaires : adresse IP, masque de sous-réseau, passerelle par défaut, serveurs DNS, etc.

**Procédure d'installation via le Gestionnaire de serveur :**

Dans le Gestionnaire de serveur, cliquer sur **Gérer > Ajouter des rôles et fonctionnalités**.

![Gestionnaire de serveur - Ajouter des rôles](images/img-011.png)

L'assistant d'installation s'ouvre. Laisser la première option par défaut (**Installation basée sur un rôle ou une fonctionnalité**).

![Assistant - Avant de commencer](images/img-012.png)

![Assistant - Type d'installation](images/img-013.png)

Sélectionner le serveur de destination.

![Assistant - Sélection du serveur](images/img-014.png)

Dans la liste des rôles, cocher **Serveur DHCP** ainsi que les fonctionnalités associées (**NET Framework**).

![Assistant - Sélection du rôle DHCP](images/img-015.png)

![Assistant - Sélection des fonctionnalités](images/img-016.png)

Lire le résumé sur le rôle DHCP puis lancer l'installation.

![Assistant - Résumé DHCP](images/img-017.png)

Lancer l'installation et attendre la fin du processus.

![Assistant - Progression de l'installation](images/img-018.png)

![Assistant - Confirmation d'installation](images/img-019.png)

Une fois l'installation terminée, vérifier dans le tableau de bord du Gestionnaire de serveur que **DHCP est affiché en vert** dans la section **Rôles et groupes de serveurs**.

![Tableau de bord - DHCP actif](images/img-020.png)

---

## Mission 3 — Créer une étendue

### 3.1 Création de l'étendue

Ouvrir l'application **DHCP** (rechercher "dhcp" dans le menu Démarrer).

![Recherche application DHCP](images/img-021.png)

Dans la console DHCP, déplier les menus et naviguer dans **IPv4** (ignorer IPv6 pour ce TP).

![Console DHCP - arborescence](images/img-022.png)

Faire un **clic droit sur IPv4** et sélectionner **Nouvelle étendue**.

![DHCP - Nouvelle étendue](images/img-023.png)

Suivre l'assistant de création :

**Nommer l'étendue :**

![Assistant - Nom de l'étendue](images/img-024.png)

**Configurer la plage d'adresses IP :**

La plage définie pour ce TP est `192.168.0.10` à `192.168.0.200` avec le masque `255.255.255.0` (/24).

![Assistant - Plage d'adresses IP](images/img-025.png)

**Configuration des exclusions (optionnel à cette étape) :**

![Assistant - Ajout d'exclusions](images/img-026.png)

**Configurer la durée du bail DHCP :**

Le bail définit la durée pendant laquelle un client peut utiliser une adresse IP attribuée. Il est exprimé en jours, heures et minutes.

> - Pour les réseaux mobiles → bail court recommandé
> - Pour les réseaux fixes de bureau → bail long recommandé

![Assistant - Durée du bail](images/img-027.png)

**Configurer le routeur par défaut (passerelle) :**

Dans ce TP, la passerelle est `192.168.0.254`. Cliquer sur **Ajouter** pour l'inclure dans la liste.

![Assistant - Routeur par défaut](images/img-028.png)

> Les serveurs WINS et DNS ne sont pas nécessaires dans ce TP.

**Configurer les options DHCP maintenant :**

![Assistant - Configuration des options DHCP](images/img-029.png)

**Activer l'étendue :**

![Assistant - Activation de l'étendue](images/img-030.png)

**Vérification :** Dans la console DHCP, un dossier **Étendue [192.168.0.0] Marlon** doit apparaître avec le sous-dossier **Pool d'adresses** confirmant la plage configurée (`192.168.0.10` → `192.168.0.200`).

![Console DHCP - Étendue créée](images/img-031.png)

**Vérification du routeur dans les Options d'étendue :**

![Options d'étendue - Routeur configuré](images/img-032.png)

---

### 3.2 Vérification côté client Windows 11

Le mini-lab est composé de :
- Une VM **Windows Server 2025** (serveur DHCP)
- Une VM **Windows 11** (client)

Configurer la VM cliente en **Réseau Interne**, puis lancer la commande suivante dans l'invite de commandes :

```cmd
ipconfig /all
```

Cette commande affiche l'intégralité de la configuration réseau et permet de vérifier :
- L'adresse IP attribuée correspond bien à la plage de l'étendue DHCP
- Le champ **Serveur DHCP** indique bien l'adresse du serveur configuré (`192.168.0.1`)

![ipconfig /all - résultat client Windows 11](images/img-033.png)

---

### 3.3 Baux d'adresse

Les **baux d'adresses** sont consultables dans la console DHCP, dossier **Baux d'adresses**. Ils répertorient toutes les adresses IP distribuées avec :

- Le nom de l'ordinateur client
- L'adresse MAC
- La date d'expiration du bail

| Adresse IP du client | Nom | Expiration du bail | Type | ID unique |
|----------------------|-----|--------------------|------|-----------|
| 192.168.0.10 | DESKTOP-N2H9BAU | 01/02/2026 10:21:51 | DHCP | 00155dc0… |

![Baux d'adresses DHCP](images/img-034.png)

---

### 3.4 Analyse WireShark

WireShark permet de capturer et analyser les trames réseau échangées entre le client et le serveur DHCP.

![WireShark - capture de trame Ethernet](images/img-035.png)

La capture montre que le poste client envoie une requête **broadcast** pour découvrir le serveur DHCP, qui lui répond en lui attribuant une adresse IP.

---

### 3.5 Libérer l'adresse IP

Pour libérer l'adresse IP actuelle, utiliser la commande :

```cmd
ipconfig /release
```

![WireShark - après release](images/img-036.png)

---

### 3.6 Renouveler l'adresse IP

Pour renouveler le bail et obtenir une nouvelle adresse IP auprès du serveur DHCP :

```cmd
ipconfig /renew
```

![ipconfig /renew - résultat](images/img-037.png)

Après exécution, l'adresse IP est renouvelée et le bail DHCP est mis à jour. Dans l'exemple du TP, le bail est passé d'une expiration à `10h21` à `10h25`, confirmant le bon renouvellement.

Après le renouvellement, une nouvelle capture WireShark montre que l'adresse IP de l'expéditeur a été modifiée et que des trames DHCP sont bien échangées entre les deux machines.

![WireShark - après renew avec trames DHCP](images/img-038.png)

---

### 3.7 Filtre WireShark udp.port==68

Après avoir stoppé la capture, appliquer le filtre suivant dans WireShark pour afficher uniquement les trames DHCP côté client (port UDP 68) :

```
udp.port==68
```

![WireShark - filtre udp.port==68](images/img-039.png)

La colonne **Info** permet d'identifier la nature de chaque trame :

| Trame | Description |
|-------|-------------|
| **DHCP Discover** | Le client cherche un serveur DHCP |
| **DHCP Offer** | Le serveur propose une adresse IP |
| **DHCP Request** | Le client accepte l'offre |
| **DHCP ACK** | Le serveur confirme l'attribution |

---

### 3.8 Schéma DORA — échanges DHCP

Le protocole DHCP repose sur un échange en 4 étapes appelé **DORA** :

```
[ CLIENT DHCP ] (Port UDP 68)          [ SERVEUR DHCP ] (Port UDP 67)
        |                                        |
        |---- Discover -----------------------> |   (Info : DHCP Discover)
        |                                        |
        |<---- Offer -------------------------- |   (Info : DHCP Offer)
        |                                        |
        |---- Request -----------------------> |   (Info : DHCP Request)
        |                                        |
        |<---- ACK ---------------------------- |   (Info : DHCP ACK)
```

> ⚠️ Schéma textuel généré à titre illustratif.

---

## Mission 4 — Créer une plage d'exclusion

Une **plage d'exclusion** empêche certaines adresses IP d'être attribuées automatiquement. Ces adresses sont réservées pour des équipements à IP fixe (imprimantes, serveurs, etc.).

### 4.1 Création

Dans la console DHCP :

1. Développer l'étendue créée
2. Cliquer sur le dossier **Pool d'adresses**
3. Faire un **clic droit** et sélectionner **Nouvelle plage d'exclusion**

![Pool d'adresses - Nouvelle plage d'exclusion](images/img-040.png)

Saisir la plage à exclure. Dans ce TP : `192.168.0.10` à `192.168.0.20`.

![Ajouter une exclusion](images/img-041.png)

Valider pour enregistrer.

![Pool d'adresses - plage d'exclusion visible](images/img-042.png)

Le pool affiche maintenant deux entrées :
- `192.168.0.10` → `192.168.0.200` : Plage de distribution
- `192.168.0.10` → `192.168.0.20` : Adresses exclues

---

### 4.2 Vérification

Après renouvellement du bail sur le client Windows 11, l'adresse IP attribuée commence à `192.168.0.21` et non à `192.168.0.10`, confirmant que la plage d'exclusion est bien active.

![Vérification exclusion - ipconfig](images/img-043.png)

---

## Mission 5 — Créer des réservations d'adresse

Une **réservation** garantit qu'un équipement identifié par son adresse MAC reçoive toujours la même adresse IP.

**Contexte :** Réservation d'adresses pour les 5 imprimantes du réseau Gal Cosmetic, dans la plage `192.168.0.100` à `192.168.0.105`.

![Plage de réservation pour imprimantes](images/img-044.png)

**Procédure :**

Dans la console DHCP, faire un **clic droit sur Réservations** et sélectionner **Nouvelle réservation**.

![Réservations - Nouvelle réservation](images/img-045.png)

Renseigner les informations de la réservation :

| Champ | Valeur exemple |
|-------|----------------|
| Nom de réservation | IGM-01 |
| Adresse IP | 192.168.0.100 |
| Adresse MAC | 90004E87BF3C |
| Description | Réservation adresse Imprimante Gal Cosmetic |
| Types pris en charge | Les deux (DHCP + BOOTP) |

![Formulaire Nouvelle réservation](images/img-046.png)

Cliquer sur **Ajouter** et répéter l'opération pour chaque imprimante (5 au total).

Résultat final dans la console DHCP — 5 réservations créées :

![5 réservations imprimantes créées](images/img-047.png)

Pour modifier une réservation existante, faire un **clic droit > Propriétés** :

![Propriétés de réservation - IGM-01](images/img-048.png)

---

## Mission 6 (Bonus) — Basculement entre deux serveurs DHCP

Le **basculement DHCP (DHCP Failover)** permet à deux serveurs DHCP de travailler ensemble pour assurer la continuité du service en cas de panne.

---

### Étape 1 — Cloner la VM Windows Server 2025

#### Sous VMware

1. Faire un **clic droit** sur la VM Windows Server 2025 → **Manage > Clone**
2. Choisir le type de clone :
   - **Clone lié** : économise de l'espace disque
   - **Clone complet** : VM totalement indépendante *(recommandé pour ce TP)*
3. ⚠️ **Cocher l'option de modification de l'adresse MAC** pour éviter les conflits réseau
4. Nommer la nouvelle VM : `WinSrv2025-DHCP2`

> Si l'option MAC n'est pas proposée automatiquement : **Settings > Network Adapter > Advanced > Generate**

#### Sous Hyper-V

1. Ouvrir le **Gestionnaire Hyper-V** (`virtmgmt.msc`)
2. Clic droit sur la VM → **Exporter** → choisir un dossier de destination
3. Clic droit dans l'interface → **Importer une machine virtuelle**
4. Choisir **"Copier la machine virtuelle (créer un ID unique)"**
5. Vérifier que la nouvelle VM a une adresse MAC différente

---

### Étape 2 — Modifier la configuration IP du serveur secondaire

Les deux serveurs DHCP doivent avoir des adresses IP différentes.

| Paramètre | Valeur |
|-----------|--------|
| Serveur DHCP principal | `192.168.0.1` |
| Serveur DHCP secondaire | `192.168.0.2` |
| Masque de sous-réseau | `255.255.255.0` |
| Passerelle par défaut | `192.168.0.254` |

Configurer l'IP statique sur le serveur secondaire (même procédure que Mission 1), puis vérifier avec :

```cmd
ipconfig /all
```

> ⚠️ Deux serveurs avec la même IP provoqueraient un conflit rendant le service inutilisable.

---

### Étape 3 — Vérifier le rôle DHCP sur le serveur secondaire

Étant donné que le serveur secondaire est un clone, le rôle DHCP est déjà installé. Vérifier que :

- Le rôle DHCP est **affiché en vert** dans le Gestionnaire de serveur
- L'étendue est **présente et active** dans la console DHCP

> ⚠️ En cas d'erreur d'autorisation après clonage : effectuer la **post-configuration DHCP** via le lien dans le Gestionnaire de serveur.

---

### Étape 4 — Configurer le basculement DHCP (Failover)

La configuration se réalise **depuis le serveur principal**.

**Procédure :**

1. Ouvrir la console DHCP → **Outils > DHCP**
2. Déplier le serveur principal → **IPv4**
3. Clic droit sur l'étendue → **Configurer le basculement...**
4. Dans le champ **Serveur partenaire**, saisir `192.168.0.2`

**Modes de basculement disponibles :**

| Mode | Hot Standby (Veille active) | Load Balance (Équilibrage) |
|------|----------------------------|---------------------------|
| Fonctionnement | Serveur secondaire en veille, n'attribue des IP qu'en cas de panne du principal | Les deux serveurs traitent les requêtes simultanément |
| Usage recommandé | Sites distants, infrastructure simple | Infrastructure locale, hautes performances |

> Pour ce TP : mode **Hot Standby** recommandé.

**Paramètres à renseigner dans l'assistant :**

| Paramètre | Valeur |
|-----------|--------|
| Nom de la relation | `DHCP-FailoverGalCosmetic` |
| Durée MCLT | Valeur par défaut (1 heure) |
| State Switchover Interval | Valeur par défaut |
| Secret partagé | `GalCosmetic2025!` |

> ⚠️ Le secret partagé doit être **identique des deux côtés**. Le noter soigneusement.

![Configuration du basculement DHCP](images/img-049.png)

---

### Étape 5 — Vérification du basculement

**Test de basculement :**

1. Sur le client Windows 11, noter l'adresse du serveur DHCP actuel avec `ipconfig /all`
2. **Éteindre ou suspendre** la VM du serveur principal (`WinSrv2025-DHCP1`)
3. Sur le client, libérer puis renouveler l'adresse IP :

```cmd
ipconfig /release
ipconfig /renew
```

4. Vérifier avec `ipconfig /all` que le **Serveur DHCP** indique désormais `192.168.0.2`

**Vérification côté serveur secondaire :**

- Ouvrir la console DHCP → **IPv4 > Baux d'adresses**
- Les baux des clients ayant obtenu leur adresse via le serveur secondaire doivent apparaître

![Baux d'adresses - serveur secondaire](images/img-050.png)

- Pour visualiser l'état du failover : clic droit sur **IPv4 > Afficher les statistiques du serveur**

![Statistiques du serveur DHCP secondaire](images/img-051.png)

---

*Documentation réalisée dans le cadre du BTS SIO 1 — Spécialité SISR*  
*Reynaud Marlon — 2025/2026*
