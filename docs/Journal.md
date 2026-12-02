# 📓 Journal de bord — Homelab

> Conception, sécurisation et documentation d'une infrastructure réseau complète à domicile, avec un budget maîtrisé.

---

## 👋 Présentation

Bonjour à toutes et à tous ! Je m'appelle Théo et je suis étudiant en deuxième année du cycle ingénieur en informatique à Polytech Dijon, spécialisé en sécurité et qualité des réseaux. À travers ce journal, je partage l'ensemble des étapes de conception et de déploiement de mon homelab.

Le projet est né d'une envie simple : **apprendre en mettant en pratique** les notions vues en cours sur une infrastructure réelle, conçue, installée et administrée de bout en bout. Il fera l'objet d'une présentation lors de la soutenance de fin d'année, mais il est avant tout mené par intérêt personnel pour le réseau et la sécurité.

---

## 🎯 Objectifs

- **Sécuriser** : un firewall dédié, une segmentation du réseau en VLAN et l'application du principe du moindre privilège entre les segments.
- **Héberger soi-même ses services** : photos, multimédia, domotique, stockage et filtrage DNS, sans dépendre de services tiers.
- **Apprendre et documenter** : chaque choix est justifié, chaque compromis est assumé, chaque erreur est consignée avec sa solution.

---

## 🗺️ Architecture cible

Le schéma ci-dessous représente l'objectif à terme. Il évoluera au fil du projet.

```mermaid
flowchart TB
    NET(("Internet")) --- FB["Freebox Pop<br/>mode bridge"]
    FB -->|WAN| FW["🔥 Firewall OPNsense<br/>ThinkCentre M710q"]
    FW -->|"Trunk 802.1Q"| SW["Switch manageable<br/>TP-Link TL-SG608E"]
    SW --> AP["📶 Point d'accès Wi-Fi<br/>TP-Link Archer C7 sous OpenWrt"]
    SW --> PVE["🖥️ Hyperviseur Proxmox<br/>Asus Vivobook X513EA"]

    subgraph SERVICES["Services hébergés"]
        IMM["Immich<br/>photos"]
        JF["Jellyfin<br/>multimédia"]
        HA["Home Assistant<br/>domotique"]
        TN["TrueNAS<br/>stockage"]
        DNS["AdGuard / Pi-hole<br/>filtrage DNS"]
    end

    PVE --> SERVICES
```

L'ensemble prendra place dans un **mini rack 10"** imprimé en 3D au fablab de l'école.

---

## 📖 Comment lire ce journal

- **Organisation par thèmes** : chaque chapitre couvre un élément du homelab, de l'achat jusqu'à la mise en service. La chronologie se lit dans l'historique des commits.
- **Documentation technique** : les procédures pas à pas se trouvent dans le dossier [`docs/`](docs/). Ce journal se concentre sur le *pourquoi* et le déroulé du projet.
- **Version anglaise** : un README en anglais présentera le projet de façon synthétique.
- **Confidentialité** : les informations sensibles (IP publique, mots de passe, adresses MAC, exports de configuration) sont volontairement absentes ou anonymisées.

---

## 📑 Sommaire

| Chapitre                                       | Statut    |
| ---------------------------------------------- | --------- |
| [🔥 Firewall — OPNsense](#-firewall--opnsense) | ✅ Terminé |
| [🔀 Switch et VLAN](#-switch-et-vlan)          | 🕓        |
| 📶 Wi-Fi — OpenWrt                             | 🕓        |
| 🖥️ Proxmox                                    | 🕓        |
| 🧩 Services                                    | 🕓        |
| 🗄️ Rack                                       | 🕓        |

---

## 💰 Budget

| Chapitre          | Montant       | Détail                                                    |
| ----------------- | ------------- | --------------------------------------------------------- |
| 🔥 Firewall       | 70 €          | ThinkCentre M710q (55 €) + adaptateur USB-A → RJ45 (15 €) |
| 🔀 Switch et VLAN | 30 €          | TP-Link TL-SG608E (30 €)                                  |
| 📶 Wi-Fi          | *à compléter* |                                                           |
| 🖥️ Proxmox       | 15 €          | Adaptateur USB-C → RJ45 (15 €)                            |
| 🧩 Services       | *à compléter* |                                                           |
| 🗄️ Rack          | *à compléter* |                                                           |
| **Total**         | **115 €**     | *mis à jour au fil du projet*                             |

---


## 🔥 Firewall — OPNsense


### 1. En bref

Le firewall est la porte d'entrée du homelab : toute communication entre Internet et le réseau de l'appartement passe par lui. Il repose sur un mini PC **Lenovo ThinkCentre M710q Tiny** reconditionné, acheté 55 €, qui fait tourner **OPNsense**. L'architecture retenue associe un **WAN physiquement séparé** et un **Router-on-a-Stick côté LAN** pour router et filtrer six VLAN. La Freebox Pop passe en mode bridge et ne fait plus que relier le réseau à la fibre.

---

### 2. Besoin et contexte

Dans une installation classique, la box de l'opérateur fait tout à la fois : modem, routeur, Wi-Fi et pare-feu basique. Tous les appareils se retrouvent sur un même réseau à plat et peuvent communiquer librement entre eux. Si un objet connecté est compromis, l'attaquant peut alors rebondir vers le reste du réseau.

L'objectif est de reprendre la main sur le réseau avec un équipement dédié capable de :

- **router** le trafic entre Internet et le réseau interne, et entre les différents segments internes ;
- **filtrer** ce trafic selon des règles explicites, en appliquant le principe du moindre privilège ;
- **segmenter** le réseau en VLAN (*Virtual LAN*, des réseaux logiques isolés qui partagent le même matériel physique) ;
- servir plus tard de socle à la **détection d'intrusion** (IDS) et au **VPN**.

Le firewall remplace donc la fonction de routeur de la Freebox Pop, qui passe en **mode bridge**. Dans ce mode, la box se contente de faire le lien entre la fibre et le réseau, sans routage, sans DHCP et sans Wi-Fi.

---

### 3. Choix et alternatives écartées

#### 3.1 Le logiciel : OPNsense plutôt que pfSense

OPNsense est né en 2015 d'un fork de pfSense. Les deux reposent sur **FreeBSD**, un système d'exploitation libre de la famille Unix réputé pour la solidité de sa pile réseau. pfSense CE est lui aussi open source : l'open source n'est donc pas, à lui seul, un critère de différenciation. Le choix d'OPNsense repose sur les points suivants :

| Critère | OPNsense | pfSense |
|---|---|---|
| Modèle de distribution | Une seule édition, entièrement open source | Édition CE open source, et pfSense Plus propriétaire mise en avant par l'éditeur |
| Mises à jour | Cycle régulier, correctifs de sécurité fréquents | Évolution de la version CE plus lente |
| Interface | Moderne, intuitive, API complète | Plus datée |
| Plugins utiles au projet | WireGuard, Suricata, Unbound intégrés | Disponibles également |

Pour un équipement exposé en permanence à Internet, la fréquence des correctifs de sécurité est le critère déterminant.

#### 3.2 La machine : ThinkCentre M710q Tiny

| Composant | Caractéristique | Intérêt pour un firewall |
|---|---|---|
| CPU | Intel Celeron G3900T : 2 cœurs / 2 threads, AES-NI, TDP 35 W | **AES-NI** : instructions qui accélèrent matériellement le chiffrement, utiles pour le VPN. **TDP 35 W** : gamme basse consommation, adaptée à un fonctionnement 24/7 |
| RAM | 8 Go (2 × 4 Go) | Largement suffisant pour OPNsense, avec de la marge pour Suricata |
| Stockage | SSD NVMe 250 Go | Un SSD supporte les écritures continues de logs |
| Format | Tiny | Compact, silencieux, compatible avec un mini rack 10" |
| Origine | Matériel professionnel reconditionné | Plateforme robuste et très répandue dans la communauté homelab |

**Limite assumée :** avec 2 cœurs, le processeur gère confortablement le routage et le filtrage, mais il pourrait devenir le goulot d'étranglement si Suricata est un jour activé en mode bloquant (voir *Perspectives*).

**HDD de 500 Go retiré.** La machine a été livrée avec un disque dur mécanique en plus du NVMe. Il a été retiré : OPNsense n'en a pas besoin, et une pièce mécanique ajoute de la consommation, de la chaleur et un risque de panne dans une machine allumée en permanence. Le disque est conservé pour un usage futur, par exemple des sauvegardes.

#### 3.3 La deuxième carte réseau

Un firewall a besoin d'au moins deux interfaces réseau (NIC : Network Interface Card) distinctes, une côté Internet (**WAN**) et une côté réseau interne (**LAN**). Le M710q ne possède qu'un seul port RJ45, et uniquement des ports USB-A. Il faut donc ajouter une carte réseau USB.

Sur FreeBSD, la compatibilité matérielle est plus restreinte que sur Linux, et c'est la **puce** de l'adaptateur qui compte, pas la marque.

| | Retenu ✅ | Écarté ❌ |
|---|---|---|
| Modèle | UGREEN USB-A → RJ45, 1 Gbps | UGREEN USB-A → RJ45, 2,5 Gbps |
| Puce | ASIX AX88179A | Realtek RTL8156BG |
| Support FreeBSD | Driver `axge`, AX88179A supporté depuis FreeBSD 13 | Retours de stabilité plus mitigés sur les puces Realtek USB |
| Prix | 15 € | 30 € |

**Pourquoi ne pas prendre le 2,5 Gbps ?** La Freebox Pop peut délivrer jusqu'à 2,5 Gbps sur un seul appareil (5 Gbps partagés entre ses ports, 900 Mbps en envoi). Mais le débit d'une chaîne réseau est celui de son maillon le plus lent. Ici, tout le trafic ressort par le port Intel du Tiny (1 Gbps), traverse le switch (ports 1 Gbps), et le Celeron ne saurait de toute façon pas router et filtrer 2,5 Gbps. Un WAN à 2,5 Gbps n'apporterait donc aucun gain tant que le reste de la chaîne reste en Gigabit. Pour une interface WAN, dont la défaillance coupe Internet pour tout l'appartement, **la stabilité prime sur le débit**.

**Compromis assumé :** l'ensemble de l'appartement partage un lien d'environ 940 Mbps utiles, au lieu d'environ 2 Gbps possibles sur un seul appareil branché directement sur la box. En pratique, l'écart reste invisible : le Wi-Fi et la plupart des appareils plafonnent en dessous de 1 Gbps, et le débit montant (900 Mbps) tient dans le lien Gigabit. Une petite part de débit théorique, non exploité, est échangée contre le contrôle total du réseau.

#### 3.4 Pourquoi l'adaptateur USB sert de WAN, et non de LAN

C'est un choix structurant, qui repose sur quatre arguments :

1. **Contrainte technique.** Le driver `axge` ne gère pas le *tagging* VLAN matériel. Or le lien LAN sera un **trunk 802.1Q**, c'est-à-dire un câble unique qui transporte plusieurs VLAN en ajoutant à chaque trame une étiquette indiquant son VLAN. Ce rôle revient donc naturellement au port Intel intégré, dont le driver est plus mature et mieux supporté.
2. **Charge de travail.** En Router-on-a-Stick, tout le trafic inter-VLAN entre et ressort par le lien LAN. C'est le lien le plus sollicité, il doit donc reposer sur l'interface la plus fiable. Le WAN, lui, ne porte qu'un lien simple, sans étiquette, vers la Freebox.
3. **Résilience.** Si l'adaptateur USB tombe en panne, seul l'accès à Internet est coupé. Le réseau interne (VLAN, DNS, services Proxmox) continue de fonctionner.
4. **Maintenance.** Un adaptateur USB se remplace en quelques secondes et pour une quinzaine d'euros, sans ouvrir la machine.

#### 3.5 L'architecture : Router-on-a-Stick côté LAN et WAN séparé

Le **Router-on-a-Stick (ROAS)** consiste à relier le routeur au switch par un seul lien trunk et à créer, sur le routeur, une **sous-interface** par VLAN. Chaque sous-interface sert de passerelle à son VLAN, et le routeur se charge du routage **et du filtrage** entre VLAN.

```mermaid
flowchart LR
    NET(("Internet")) --- FB["Freebox Pop<br/>mode bridge"]
    FB -->|"WAN<br/>adaptateur USB AX88179A"| FW["OPNsense<br/>ThinkCentre M710q"]
    FW -->|"Trunk 802.1Q<br/>port Intel intégré"| SW["Switch<br/>TP-Link TL-SG608E"]
    SW --> V10["VLAN 10<br/>Management"]
    SW --> V20["VLAN 20<br/>LAN"]
    SW --> V30["VLAN 30<br/>IoT"]
    SW --> V40["VLAN 40<br/>Invités"]
    SW --> V50["VLAN 50<br/>Services"]
    SW --> V60["VLAN 60<br/>Lab isolé"]
```

**Plan de VLAN :**

| ID | Nom | Rôle |
|---|---|---|
| 10 | Management | Administration des équipements (firewall, switch, hyperviseur) |
| 20 | LAN | Postes et appareils personnels de confiance |
| 30 | IoT | Objets connectés, isolés du reste |
| 40 | Invités | Accès Internet uniquement |
| 50 | Services | Services hébergés sur Proxmox, accessibles uniquement depuis le réseau interne ou en VPN |
| 60 | Lab isolé | Environnement de test, sans route vers les autres VLAN |

> [!NOTE]
> Le VLAN 50 devait initialement être une **DMZ**, une zone destinée aux services exposés sur Internet. Aucun service ne sera exposé publiquement : l'accès à distance passera exclusivement par le VPN WireGuard. Le VLAN a donc été renommé **Services**. Exposer un service directement sur Internet augmente fortement la surface d'attaque, alors qu'un VPN n'expose qu'un seul port, chiffré et authentifié.

Le plan d'adressage détaillé, l'attribution des ports du switch et la matrice des flux sont présentés en section 3.7. La configuration des ports du switch est documentée dans le chapitre **Switch**. Le DNS (AdGuard ou Pi-hole sur Proxmox) est traité dans le chapitre **Proxmox**.

---

#### 3.6 Le système de fichiers : ZFS plutôt qu'UFS

Un système de fichiers définit la façon dont les données sont organisées et écrites sur le disque. L'installateur d'OPNsense en propose deux :

| | UFS | ZFS |
|---|---|---|
| Âge | Système historique de FreeBSD | Système moderne |
| Coupure de courant | Risque de corruption si elle survient pendant une écriture | Écrit les nouvelles données à côté des anciennes avant de valider (*copy-on-write*) : le disque reste cohérent |
| Intégrité des données | Pas de vérification | Chaque bloc porte une somme de contrôle : la corruption silencieuse est détectée |
| Snapshots | Non | Oui : retour arrière possible après une mise à jour ratée |
| Ressources | Très léger | Plus gourmand en RAM, mais 8 Go suffisent largement |

ZFS a été retenu pour deux raisons concrètes : la **résistance aux coupures de courant**, essentielle en l'absence d'onduleur, et les **snapshots**, qui permettent de revenir en arrière en quelques minutes avant une mise à jour majeure.

**Limite :** avec un seul disque, ZFS ne protège pas contre une panne du NVMe lui-même, ce qui demanderait un second disque en miroir. L'export régulier de la configuration reste donc indispensable.

---

#### 3.7 Plan d'adressage, ports et matrice des flux

**Règle d'adressage : `10.0.<VLAN>.0/24`.** Le numéro du VLAN devient le troisième octet de l'adresse : une adresse en `10.0.30.x` appartient donc forcément au VLAN 30 (IoT). Le plan est lisible au premier coup d'œil, ce qui limite les erreurs de configuration.

**Pourquoi la plage `10.0.0.0/8` plutôt que `192.168.x.x` ?** Les plages `192.168.0.x` et `192.168.1.x` sont utilisées par la quasi-totalité des box, des hôtels et des réseaux publics. Lors d'une connexion au homelab en VPN depuis l'un de ces réseaux, un chevauchement d'adresses rendrait certaines machines injoignables. La plage `10.x`, bien moins utilisée par les réseaux grand public, évite ce problème et laisse en plus une grande marge pour de futurs VLAN.

| VLAN | Nom | Sous-réseau | Passerelle |
|---|---|---|---|
| 10 | Management | `10.0.10.0/24` | `10.0.10.1` |
| 20 | LAN | `10.0.20.0/24` | `10.0.20.1` |
| 30 | IoT | `10.0.30.0/24` | `10.0.30.1` |
| 40 | Invités | `10.0.40.0/24` | `10.0.40.1` |
| 50 | Services | `10.0.50.0/24` | `10.0.50.1` |
| 60 | Lab isolé | `10.0.60.0/24` | `10.0.60.1` |

**Découpage de chaque sous-réseau :**

| Plage | Usage |
|---|---|
| `.1` | Passerelle (OPNsense) |
| `.2` → `.49` | Adresses fixes : infrastructure et serveurs |
| `.50` → `.99` | Réservations DHCP : appareils à adresse stable |
| `.100` → `.199` | DHCP dynamique |

**Adresses de l'infrastructure (VLAN 10) :** OPNsense `.1`, switch `.2`, point d'accès Archer C7 `.3`, hôte Proxmox `.10`.

**Attribution des ports du switch (TP-Link TL-SG608E) :**

| Port | Branché sur | Mode | VLAN |
|---|---|---|---|
| 1 | OPNsense (`em0`) | Trunk | 10, 20, 30, 40, 50, 60 étiquetés |
| 2 | Proxmox (Vivobook) | Trunk | 10 non étiqueté (hôte), 50 et 60 étiquetés (machines virtuelles) |
| 3 | Point d'accès Archer C7 | Trunk | 10 non étiqueté (administration), 20, 30 et 40 étiquetés (un SSID par VLAN) |
| 4 | Poste filaire | Access | 20 |
| 5 | **Port de secours d'administration** | Access | 10 |
| 6 | Lab physique | Access | 60 |
| 7-8 | Libres | — | — |

Le port 5 est un filet de sécurité : en cas d'erreur de filtrage bloquant l'accès à l'administration, un poste branché sur ce port se retrouve directement dans le VLAN Management.

Le VLAN 1, VLAN par défaut du switch, a été retiré du trunk. Les choix correspondants (VLAN 999 « trou noir », ports libres désactivés) sont expliqués dans le chapitre [Switch et VLAN](#-switch-et-vlan).

**Matrice des flux.** Tout est interdit par défaut, seul le strict nécessaire est autorisé (principe du moindre privilège) :

| Source ↓ / Destination → | Management | LAN | IoT | Services | Lab | Internet |
|---|---|---|---|---|---|---|
| **Management** | — | ❌ | ❌ | ❌ | ❌ | ✅ |
| **LAN** | ⚠️ poste d'administration uniquement | — | ❌ | ✅ | ❌ | ✅ |
| **IoT** | ❌ | ❌ | — | ❌ | ❌ | ✅ |
| **Invités** | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ |
| **Services** | ❌ | ❌ | ✅ Home Assistant uniquement | — | ❌ | ✅ |
| **Lab** | ❌ | ❌ | ❌ | ❌ | — | ❌ (règle temporaire activée à la demande) |

Tous les VLAN peuvent en outre interroger OPNsense pour la résolution DNS et la synchronisation de l'heure (NTP), et rien d'autre sur le firewall.

**L'administration d'OPNsense** passe par une adresse unique, `10.0.10.1`, joignable depuis le VLAN Management et depuis le poste d'administration. L'interface web ne répond sur aucune autre adresse interne, à l'exception de l'accès de secours décrit dans le chapitre [Switch et VLAN](#-switch-et-vlan).

**Le poste d'administration.** L'ordinateur portable personnel sert de poste d'administration depuis le LAN, **uniquement en filaire**. Une **réservation DHCP** associe l'adresse MAC de la carte Ethernet de son hub USB-C (puce ASIX) à une adresse fixe, `10.0.20.50`, et une règle de filtrage autorise uniquement cette adresse à joindre le VLAN Management. L'adresse MAC appartenant au hub et non au portable, la réservation suit le hub : en cas de changement de hub, elle doit être mise à jour. En Wi-Fi, le portable reçoit une adresse dynamique ordinaire et n'a aucun accès à l'administration. Exiger un câble réduit encore la surface d'attaque : aucun accès d'administration ne transite par les ondes.

*Point d'attention :* en Wi-Fi, Windows peut utiliser des « adresses matérielles aléatoires », c'est-à-dire une adresse MAC inventée pour chaque réseau, pour protéger la vie privée. Une réservation DHCP sur une carte Wi-Fi exigerait donc de désactiver cette option. Le choix d'une administration uniquement filaire évite ce problème.

En cas de perte du portable ou de problème de filtrage, le **port 5 du switch** (en mode access sur le VLAN 10) permet d'administrer le réseau depuis n'importe quel poste filaire.

---

### 4. Achat

| Élément | Source | Prix | 
|---|---|---|
| Lenovo ThinkCentre M710q Tiny (G3900T, 8 Go, NVMe 250 Go) | Leboncoin | 55,00 € |
| Adaptateur UGREEN USB-A → RJ45 1 Gbps (AX88179A) | Amazon | 15 € |
| **Total** | | **70 €** | |

<!-- Photos à ajouter :
![Le ThinkCentre M710q Tiny](photos/firewall/tiny-exterieur.jpg)
-->

**Vérifications à la réception **

- Démarrage correct sous le Windows préinstallé.
- BIOS accessible et **non verrouillé** par un mot de passe administrateur. C'est un point à vérifier systématiquement sur du matériel d'entreprise reconditionné : sans accès au BIOS, impossible de démarrer sur une clé USB pour installer OPNsense.
- Ouverture du boîtier : intérieur en très bon état, sans poussière excessive ni trace d'oxydation.
- Retrait du HDD de 500 Go.


### 5. Mise en œuvre

> Procédure détaillée, pas à pas : [docs/02-firewall-opnsense.md](docs/02-firewall-opnsense.md)

#### 5.1 Préparation 

**IPv4 fullstack.** Faute d'adresses IPv4 disponibles, Free partage souvent une même adresse IPv4 publique entre plusieurs abonnés, chacun ne recevant qu'une plage de ports. Par exemple, avec une adresse fictive :

| Abonné | Adresse publique | Ports attribués |
|---|---|---|
| Abonné A | 203.0.113.42 | 0 → 16 383 |
| Abonné B | 203.0.113.42 | 16 384 → 32 767 |
| Abonné C | 203.0.113.42 | 32 768 → 49 151 |
| Abonné D | 203.0.113.42 | 49 152 → 65 535 |

Avec une IP partagée, c'est la Freebox qui restreint les connexions à la bonne plage de ports. En mode bridge, elle ne joue plus ce rôle : OPNsense utiliserait des ports hors de la plage et la connexion ne fonctionnerait pas correctement. **Le mode bridge suppose donc une IPv4 fullstack**, c'est-à-dire une adresse dédiée avec l'ensemble de ses 65 535 ports.

La demande se fait gratuitement depuis l'espace abonné Free. Elle est irréversible : il n'est plus possible de revenir à une IP partagée, ce qui ne présente aucun intérêt ici. Le changement a été vérifié de deux façons : l'option apparaît comme active dans l'espace abonné, Freebox OS affiche la nouvelle adresse sans restriction de ports. Avantages supplémentaires : l'adresse est fixe, et le port standard de WireGuard sera utilisable plus tard.

🔗 [En savoir plus sur l'IPv4 fullstack chez Free](https://www.mon-ip.fr/ip-fixe-v4-full-stack-free-guide/)

**Image d'installation.** L'image *vga* d'OPNsense 26.7, prévue pour une installation depuis une clé USB, a été téléchargée puis vérifiée par sa somme de contrôle SHA-256, sous Windows avec PowerShell :

```powershell
(Get-FileHash .\OPNsense-26.7-vga-amd64.img.bz2 -Algorithm SHA256).Hash -eq "<hash officiel>"
# Résultat : True
```

Cette vérification garantit l'**intégrité** du fichier : il n'a pas été altéré pendant le téléchargement. Elle ne garantit pas son **authenticité** : si le miroir de téléchargement était compromis, un attaquant pourrait modifier à la fois l'image et le fichier de hash. Pour prouver l'authenticité, OPNsense fournit aussi une signature à vérifier avec sa clé publique. 

**Plan de retour arrière.** L'application Freebox Connect a été installée sur le téléphone. En mode bridge, l'interface de la Freebox peut devenir difficile à joindre, et l'application permet alors de changer de mode ou de redémarrer la box depuis le réseau mobile.

#### 5.2 Configuration du BIOS 

| Réglage | Valeur | Raison |
|---|---|---|
| Secure Boot | Désactivé | L'installateur d'OPNsense ne démarre pas avec |
| After Power Loss | Power On | Après une coupure de courant, le firewall redémarre seul. Sans ce réglage, tout l'appartement reste sans Internet jusqu'à une intervention manuelle |
| Mot de passe Administrator | Défini | Empêche une personne ayant un accès physique de modifier les réglages ou de démarrer un autre système |
| Mot de passe Power-On | **Non défini** | Il bloquerait le démarrage sur l'écran de saisie après chaque coupure de courant, ce qui annulerait le réglage *After Power Loss* |
| Ordre de démarrage | NVMe uniquement, démarrage USB désactivé | Empêche une personne ayant un accès physique d'altérer le système |

Le mot de passe BIOS se contourne en ouvrant le boîtier pour réinitialiser la mémoire CMOS : c'est une couche de défense supplémentaire, sans coût, et non une protection absolue. C'est le principe de la **défense en profondeur**. Il suffira de le retirer avant une éventuelle revente.

#### 5.3 Installation d'OPNsense 

| Étape | Choix |
|---|---|
| Disposition du clavier | French (AZERTY) |
| Mode d'installation | Install (ZFS) |
| Type de pool ZFS | *stripe* (un seul disque) |
| Disque cible | NVMe 250 Go |
| Mot de passe root | Défini, stocké dans un gestionnaire de mots de passe |

**Assignation des interfaces** depuis la console :

| Rôle | Interface | Matériel | Adresse |
|---|---|---|---|
| WAN | `ue0` | Adaptateur USB AX88179A | Reçue en DHCP de la Freebox (192.168.1.x) |
| LAN | `em0` | Port Intel intégré | `192.168.10.1/24`, serveur DHCP de `.100` à `.200` |

**Pourquoi `192.168.10.1` et pas l'adresse par défaut ?** Par défaut, OPNsense configure son LAN en `192.168.1.1/24`. Or, pendant la phase de préparation, le WAN est branché sur la Freebox, qui distribue elle aussi des adresses en `192.168.1.x`. Avec le même réseau des deux côtés, OPNsense ne pourrait plus distinguer l'intérieur de l'extérieur. L'adresse du LAN a donc été changée. C'est une adresse **temporaire** : le plan d'adressage définitif sera défini avec les VLAN.

#### 5.4 Méthode de bascule en trois temps

Passer la Freebox en mode bridge lui retire son rôle de routeur. Si OPNsense n'est pas prêt à ce moment-là, tout l'appartement perd l'accès à Internet. La migration suit donc trois temps :

| Étape | Description | Statut |
|---|---|---|
| **1. Préparation** | Le WAN du Tiny est branché sur la Freebox, qui reste en mode routeur : c'est un **double NAT temporaire**. OPNsense peut ainsi se mettre à jour et installer ses plugins, pendant que la Freebox continue de servir l'appartement. Toute la configuration se fait depuis un PC branché directement sur le port LAN du Tiny. | En cours |
| **2. Bascule** | Passage de la Freebox en mode bridge, WAN branché sur le port 2,5 Gbps de la Freebox, puis tests de connectivité. Mise en service en IPv4 uniquement dans un premier temps. Aucun impact sur les services Free : ni TV ni téléphonie utilisées. | En attente |
| **3. Plan de retour arrière** | Le mode bridge est réversible. En cas d'échec : retour en mode routeur via Freebox Connect, ou via un PC branché directement sur la Freebox. En dernier recours, une réinitialisation usine de la Freebox. | Préparé  |



#### 5.5 Stabilisation du lien WAN 

Lors de la première session de configuration, le lien WAN coupait plusieurs fois par seconde, ce qui rendait la connexion lente puis inexistante. Après diagnostic (détaillé dans la section 6), la cause était un bug connu du pilote FreeBSD `axge` avec la puce AX88179A.

**Le contournement.** L'adaptateur sait se présenter au système de deux façons :

| Configuration USB | Présentation | Pilote FreeBSD |
|---|---|---|
| 0 (par défaut) | Puce ASIX AX88179A | `axge`, spécifique, instable avec cette puce |
| 1 | Carte réseau USB standard (norme CDC Ethernet) | `cdce`, générique et stable |

La commande `usbconfig -d <périphérique> set_config 1` bascule l'adaptateur en configuration 1. Aucun pilote externe n'est installé : `cdce` fait déjà partie de FreeBSD.

**L'automatisation.** Ce réglage ne survit pas au redémarrage. Il est donc réappliqué automatiquement par **devd**, le service FreeBSD qui réagit aux branchements de périphériques :

- une règle (`/usr/local/etc/devd/axge-cdce.conf`) détecte l'apparition de l'adaptateur grâce à ses identifiants USB (fabricant `0x0b95`, modèle `0x1790`) ;
- elle lance un script (`/usr/local/sbin/axge-to-cdce.sh`) qui bascule l'adaptateur en configuration 1, sauf s'il l'est déjà, et consigne l'action dans les journaux système.

La bascule fonctionne ainsi au démarrage comme lors d'un débranchement de l'adaptateur. Le contenu exact des deux fichiers est disponible dans [docs/02-firewall-opnsense.md](docs/02-firewall-opnsense.md).

**Résultat mesuré** (en double NAT, à travers la Freebox puis OPNsense) :

| Mesure | Valeur |
|---|---|
| Débit descendant | 743 Mbps |
| Débit montant | 871 Mbps |
| Latence | 14 ms |
| Coupures | Aucune |

Le débit reste proche du maximum pratique d'un lien Gigabit (environ 940 Mbps) et du débit montant du forfait (900 Mbps). Le passage par `cdce` n'a donc pas de coût de performance visible ici.

#### 5.6 Mise à jour et configuration de base 

**Snapshots ZFS.** Avant chaque étape sensible, un snapshot du système a été créé depuis *System → Snapshots* :

| Snapshot | Moment |
|---|---|
| `post-install` | Juste après l'installation |
| `wan-cdce-ok` | Après la validation du correctif `cdce` |
| Snapshot post-mise à jour | Après le passage en 26.7.6 |

Un snapshot ZFS est un environnement de démarrage complet : en cas de problème, il suffit de l'activer et de redémarrer pour retrouver l'état exact du système à ce moment-là. Comme les snapshots sont stockés sur le même disque, ils ne remplacent pas une sauvegarde externe de la configuration.

**Mise à jour.** Le système est passé de la version 26.7 à la version **26.7.6** depuis *System → Firmware*. Une première tentative avait échoué silencieusement à cause des coupures du lien WAN. Le contournement `cdce` est resté actif après la mise à jour.

**Assistant de configuration** (*System → Wizard*) :

| Paramètre | Valeur | Justification |
|---|---|---|
| Domaine | `internal` | Domaine réservé par l'ICANN (Internet Corporation for Assigned Names and Numbers) à un usage privé. `.local` est à éviter : il entre en conflit avec la découverte automatique d'appareils (mDNS) |
| Résolution DNS | Unbound en mode récursif, **DNSSEC** activé | OPNsense interroge directement les serveurs racine au lieu de déléguer à un tiers (Free, Google…). DNSSEC vérifie les signatures des réponses et protège contre l'empoisonnement de cache |
| Override DNS | Désactivé | Le firewall n'utilise pas les serveurs DNS fournis par la Freebox |
| Fuseau horaire | Europe/Paris | Des journaux correctement horodatés. Une horloge juste est aussi nécessaire à la validation des certificats et de DNSSEC |
| WAN | DHCP | Adresse fournie par la Freebox pendant la phase de préparation |
| Block RFC1918 | **Désactivé temporairement** | Pendant le double NAT, le WAN est lui-même dans un réseau privé (192.168.1.x). À réactiver après la bascule |
| Block bogon networks | Activé | Rejette les plages d'adresses qui ne devraient jamais circuler sur Internet |
| LAN | `192.168.10.1/24` | Inchangé |

#### 5.7 Durcissement et sauvegarde
 
Le durcissement consiste à **réduire la surface d'attaque** du firewall : fermer tout ce qui n'est pas nécessaire, et protéger fortement ce qui reste ouvert. Les parties A, B et C sont terminées ✅. Elles répondent à trois questions : **d'où** peut-on administrer le firewall, **qui** l'administre, et **comment le prouver**.
 
**A. D'où : l'accès à l'administration** (*System → Settings → Administration*)
 
| Réglage                      | Valeur                       | Justification                                                                                                                                                                                                                                                          |
| ---------------------------- | ---------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Protocole de l'interface web | HTTPS                        | Les échanges sont chiffrés, mot de passe compris                                                                                                                                                                                                                       |
| Port                         | 443 (inchangé)               | Changer de port relève de la sécurité par l'obscurité et n'apporte rien de réel                                                                                                                                                                                        |
| Expiration de session        | 30 minutes                   | Une session oubliée se ferme d'elle-même                                                                                                                                                                                                                               |
| *Listen interfaces*          | **LAN et MANAGEMENT**        | L'interface d'administration n'est jamais exposée côté WAN. Initialement limitée au LAN, elle écoute aussi sur le VLAN 10 Management depuis la mise en place du switch ; le LAN est conservé comme accès de secours (voir chapitre [Switch et VLAN](#-switch-et-vlan)) |
| *DNS rebind check*           | Activé                       | Protège contre une attaque qui utilise le navigateur pour atteindre l'interface                                                                                                                                                                                        |
| SSH                          | **Désactivé**                | Inutile pour l'instant : un service fermé ne peut pas être attaqué                                                                                                                                                                                                     |
| Menu de la console           | **Protégé par mot de passe** | Un clavier branché sur le Tiny ne donne plus accès au menu sans authentification                                                                                                                                                                                       |
 
La règle *anti-lockout*, qui empêche de se bloquer soi-même hors de l'interface depuis le LAN, a été conservée.
 
**B. Qui : un compte administrateur nominatif**
 
Le compte `root` existe sur toutes les installations d'OPNsense. L'utiliser au quotidien pose trois problèmes :
 
1. **L'identifiant est connu d'avance.** Un attaquant n'a plus qu'une inconnue à trouver, le mot de passe. Avec un compte personnel, il doit deviner l'identifiant **et** le mot de passe.
2. **Les journaux sont anonymes.** Une action enregistrée sous `root` ne dit pas qui l'a effectuée. Les comptes nominatifs assurent la **traçabilité** (ou imputabilité), une règle de base en entreprise.
3. **L'usage courant et l'accès de secours doivent être séparés.** Le compte personnel sert au quotidien. `root` est conservé comme une clé de secours, utilisable uniquement depuis la console physique.
 
Un compte personnel a donc été créé dans le groupe **admins**, avec les mêmes droits que `root` dans l'interface web et un mot de passe distinct.
 
**C. Comment le prouver : la double authentification (TOTP)**
 
Une authentification forte combine des facteurs de **natures différentes** :
 
| Facteur | Exemple | Utilisé ici |
|---|---|---|
| Ce que l'on **sait** | Un mot de passe | ✅ Mot de passe du compte |
| Ce que l'on **possède** | Un téléphone, une clé physique | ✅ Téléphone avec l'application **2FAS** |
| Ce que l'on **est** | Une empreinte digitale | — |
 
Pour se connecter, un attaquant devrait à la fois connaître le mot de passe **et** disposer du téléphone.
 
**Le fonctionnement de TOTP** (*Time-based One-Time Password*) :
 
1. **Le secret partagé.** En scannant un QR code, le téléphone et OPNsense enregistrent la même clé secrète. C'est le seul moment où elle circule.
2. **Le calcul indépendant.** Toutes les 30 secondes, chacun combine cette clé avec l'heure courante à travers une fonction cryptographique, et obtient le même code à six chiffres, sans jamais communiquer avec l'autre.
3. **La vérification.** À la connexion, OPNsense compare le code saisi avec celui qu'il a calculé.
 
Conséquences : le téléphone n'a pas besoin d'Internet, un code intercepté expire en une trentaine de secondes, les horloges doivent être synchronisées (d'où l'importance du NTP), et **le QR code ne doit jamais être diffusé**, puisqu'il contient le secret.
 
| Menace | Sans TOTP | Avec TOTP |
|---|---|---|
| Mot de passe deviné par force brute | Accès obtenu | Bloqué |
| Mot de passe réutilisé, divulgué lors d'une fuite sur un autre site | Accès obtenu | Bloqué |
| Logiciel espion enregistrant les frappes clavier | Accès durable | Code expiré en 30 secondes |
| Regard par-dessus l'épaule | Accès obtenu | Bloqué |
 
**Mise en œuvre :**
 
1. Création d'un serveur d'authentification de type *Local + Timebased One Time Password* (*System → Access → Servers*), avec des codes de six chiffres et l'ordre « mot de passe puis code ».
2. Génération du secret TOTP sur le compte personnel, puis association avec **2FAS**, une application open source.
3. **Test avant activation** avec le testeur intégré (*System → Access → Tester*) : l'authentification doit réussir avant toute bascule.
4. Activation du serveur TOTP comme unique méthode d'authentification de l'interface web, puis vérification dans une fenêtre de navigation privée, sans fermer la session en cours.
 
Comme `root` n'a pas de secret TOTP, il ne peut plus se connecter à l'interface web : il reste utilisable **uniquement depuis la console physique**. En cas de blocage, la console permet de réinitialiser le mot de passe root (option 3) et de restaurer les accès par défaut à l'interface web (option 2).
 
**Niveau de risque, en toute honnêteté.** L'interface n'écoutant que sur le LAN, elle est inaccessible depuis Internet. Le risque résiduel est celui d'un **appareil compromis sur le réseau local**, par exemple un objet connecté piraté. C'est précisément le scénario contre lequel la segmentation en VLAN et le TOTP se complètent. Le TOTP n'est pas indispensable dans un homelab, mais il est gratuit, rapide à mettre en place, et c'est la norme en entreprise pour tout accès d'administration.
 
**Contreparties :** la perte du téléphone empêche la connexion à l'interface web. Parades : une sauvegarde chiffrée des secrets exportée depuis 2FAS, et en dernier recours la console physique.

**D. Sauvegarde de la configuration**

La configuration complète (`config.xml`) a été exportée **chiffrée** depuis *System → Configuration → Backups* et stockée hors du dépôt GitHub. Un snapshot ZFS reste sur le même disque que le système : seul un export externe protège contre une panne du NVMe. Un snapshot `durcissement-ok` a également été créé. Après la dernière mise à jour, le contournement `cdce` a été vérifié depuis les journaux système (*System → Log Files → General*, filtres `axge-to-cdce` et `cdce0`).

#### 5.8 Configuration des VLAN et du routage inter-VLAN 

**Les sous-interfaces VLAN.** Les six VLAN ont été créés comme sous-interfaces étiquetées (802.1Q) de la carte Intel `em0`, qui deviendra le lien trunk vers le switch :

| Périphérique | VLAN | Interface | Adresse |
|---|---|---|---|
| `vlan0.10` | 10 | MANAGEMENT | `10.0.10.1/24` |
| `vlan0.20` | 20 | USERS (VLAN 20 « LAN ») | `10.0.20.1/24` |
| `vlan0.30` | 30 | IOT | `10.0.30.1/24` |
| `vlan0.40` | 40 | GUEST | `10.0.40.1/24` |
| `vlan0.50` | 50 | SERVICES | `10.0.50.1/24` |
| `vlan0.60` | 60 | LAB | `10.0.60.1/24` |

Le VLAN 20 s'appelle `USERS` dans OPNsense pour éviter toute confusion avec l'interface `LAN` existante (`192.168.10.1`, non étiquetée), conservée temporairement comme accès d'administration pendant la migration. Les interfaces internes n'ont **aucune passerelle amont** : seule l'interface tournée vers Internet (WAN) en possède une. Dans le cas contraire, OPNsense traiterait l'interface comme une sortie vers l'extérieur.

Les sous-interfaces VLAN cohabitent avec l'interface non étiquetée d'origine sur la même carte : leur création n'a eu aucun impact sur l'accès d'administration existant.

**Le DHCP.** OPNsense 26.7 utilise **Dnsmasq** comme serveur DHCP par défaut (ISC et Kea sont désormais marqués comme anciens). Une plage dynamique `.100` → `.199` a été créée sur chaque VLAN. Dnsmasq annonce automatiquement l'adresse de l'interface (`10.0.X.1`) comme passerelle et comme serveur DNS, et c'est **Unbound** qui répond aux requêtes DNS. Dnsmasq écoute sur le port 53053 pour ne pas entrer en conflit avec lui.

| Réglage Dnsmasq | Valeur | Justification |
|---|---|---|
| Interfaces | Les six VLAN et le LAN temporaire | **Jamais le WAN** : un serveur DHCP ne doit pas distribuer d'adresses côté Internet |
| *DHCP register firewall rules* | Activé | Crée automatiquement les règles autorisant le DHCP, tout le reste étant bloqué par défaut |

**La réservation du poste d'administration.** Dans *Dnsmasq → Hosts*, l'adresse MAC de la carte Ethernet du hub USB-C est associée à `10.0.20.50` (voir section 3.7). L'adresse MAC doit être saisie au format `aa:bb:cc:dd:ee:ff`, avec des deux-points : au format de Windows, avec des tirets, la réservation est ignorée sans aucun message d'erreur (voir chapitre [Switch et VLAN](#-switch-et-vlan), section 6).

> [!NOTE]
> Ces réglages ont été testés une fois le switch configuré avec son trunk : voir le chapitre [Switch et VLAN](#-switch-et-vlan), section 5.5. Seuls les accès d'administration sont ouverts pour l'instant. La matrice des flux complète (DNS, NTP, accès à Internet, flux entre VLAN) fera l'objet de la section 5.9.

### 6. Problèmes rencontrés et solutions

| Problème | Cause | Solution |
|---|---|---|
| Risque de conflit d'adresses entre le WAN et le LAN pendant la préparation | Le LAN par défaut d'OPNsense (`192.168.1.1/24`) est dans le même réseau que celui distribué par la Freebox | Anticipé : LAN configuré en `192.168.10.1/24` dès l'installation |
| L'interface de la Freebox peut devenir inaccessible une fois le mode bridge activé | Comportement signalé par plusieurs abonnés Free | Anticipé : retour arrière prévu via l'application Freebox Connect |


#### Le lien WAN instable : diagnostic complet

C'est le principal problème rencontré sur ce chapitre. Sa résolution a suivi une démarche d'élimination méthodique.

**1. Les symptômes.** Le WAN n'obtenait pas d'adresse IPv4, alors que le lien apparaissait actif et qu'une adresse IPv6 était reçue. Un redémarrage du Tiny a semblé régler le problème. Ensuite, la connexion est devenue alternativement très lente puis inexistante, et la mise à jour d'OPNsense échouait sans message d'erreur.

**2. La fausse piste.** Le premier diagnostic attribuait l'absence d'adresse à l'**ordre de démarrage** : le Tiny aurait démarré avant la Freebox. L'hypothèse était plausible, mais fausse. Le redémarrage n'avait fait que tomber, par chance, sur un moment où le lien était actif.

**3. Le découpage en couches.** Trois tests ont permis de localiser le problème :

| Test | Résultat | Conclusion |
|---|---|---|
| `ping -t 1.1.1.1` depuis le PC | « Impossible de joindre l'hôte », renvoyé par 192.168.10.1 | OPNsense n'a plus de route vers Internet : le problème est côté WAN |
| Navigation depuis un téléphone en Wi-Fi sur la Freebox | Parfaite | La Freebox et la fibre sont hors de cause |
| Journaux système d'OPNsense | `ue0: link state changed to DOWN` puis `UP`, plusieurs fois par seconde | Le lien Ethernet de l'adaptateur USB oscille en permanence |

**4. L'élimination des causes physiques.** Changement de port sur la Freebox (1 Gbps au lieu de 2,5 Gbps), changement de câble, changement de port USB sur le Tiny : aucun effet.

**5. Le test décisif.** Branché sur un PC Windows, directement sur la Freebox, l'adaptateur fonctionnait parfaitement. Le matériel était donc sain, et le problème venait de sa prise en charge par FreeBSD.

**6. La cause.** Un bug connu et documenté : le pilote FreeBSD `axge` provoque une oscillation du lien avec la puce AX88179A ([bug FreeBSD n° 267514](https://www.mail-archive.com/usb@freebsd.org/msg01348.html)). Le problème est toujours présent sur FreeBSD 15.1, la base d'OPNsense 26.7.

**7. La solution.** Bascule de l'adaptateur sur le pilote générique `cdce`, automatisée par une règle `devd` (voir section 5.5). Résultat : plus aucune coupure, et un débit de 743 / 871 Mbps.

**Alternatives envisagées, en cas d'échec de ce contournement :**
- passer au *Router-on-a-Stick* intégral, avec le WAN dans un VLAN dédié sur le port Intel : aucun achat, mais une séparation WAN/LAN seulement logique ;
- changer d'adaptateur, par exemple pour une puce Realtek avec le pilote `ure`, avec un risque similaire, les adaptateurs USB restant fragiles sous FreeBSD ;
- installer une carte réseau PCIe : impossible sur le M710q, qui n'a pas d'emplacement prévu à cet effet.


---

### 7. Ce que j'ai appris
 
- **Raisonner sur la chaîne complète.** Le débit réel est celui du maillon le plus lent. Un composant plus rapide n'apporte rien s'il est isolé dans une chaîne plus lente.
- **La puce compte plus que la marque.** Sur FreeBSD, la compatibilité d'une carte réseau dépend de son contrôleur et du driver associé, ce qui impose de vérifier les spécifications avant d'acheter.
- **Faire des compromis explicites.** Chaque choix (débit contre stabilité, simplicité contre séparation physique) a été documenté avec ses avantages et ses limites.
- **La sécurité se construit dès l'architecture.** La séparation physique WAN/LAN supprime une classe entière d'erreurs de configuration, au lieu de compter sur une configuration sans faille.
- **Intégrité n'est pas authenticité.** Un hash prouve qu'un fichier n'a pas été altéré, pas qu'il provient bien de l'éditeur. Seule une signature apporte cette garantie.
- **Les réglages de sécurité peuvent se contredire.** Un mot de passe au démarrage protège la machine, mais empêcherait le firewall de redémarrer seul après une coupure. La disponibilité fait aussi partie de la sécurité.
- **« Supporté » ne veut pas dire « stable ».** Un matériel listé comme compatible peut se révéler instable en pratique. Les rapports de bug et les retours d'utilisateurs valent autant que la documentation officielle.
- **Diagnostiquer par couches et par élimination.** Séparer le physique, la liaison, le réseau et le DNS, puis ne changer qu'un seul paramètre à la fois. Le test croisé (le même adaptateur sous Windows) a permis de localiser la cause en un seul essai.
- **Se méfier du premier diagnostic.** L'hypothèse de l'ordre de démarrage semblait confirmée par un redémarrage réussi, alors qu'il s'agissait d'une coïncidence. Un symptôme qui disparaît n'est pas un problème résolu.
- **Réduire la surface d'attaque avant de la protéger.** Le meilleur service à sécuriser est celui qui n'est pas exposé : interface d'administration limitée au LAN, SSH fermé.
- **Séparer l'identité de la preuve.** Un compte nominatif dit *qui* administre, la double authentification *prouve* que c'est bien lui. Les deux répondent à des besoins différents : la traçabilité et l'authentification forte.
- **Toujours tester avant de verrouiller.** Le TOTP a été validé avec le testeur intégré puis dans une fenêtre privée avant de désactiver l'ancienne méthode, en gardant la console physique comme accès de secours.
- **Toujours prévoir le retour arrière.** Chaque étape risquée (bascule, mises à jour) est préparée avec un moyen de revenir en arrière : plan de retour pour la Freebox, snapshots ZFS, exports de configuration.
 
---
 
### 8. Perspectives 🔭
 
| Évolution                               | Description                                                                                                                                                                           | Point d'attention                                                                                                                                                                 |
| --------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Suricata**                            | IDS (*Intrusion Detection System*, qui détecte et alerte) dans un premier temps, puis IPS (*Intrusion Prevention System*, qui bloque en temps réel) si les performances le permettent | Avec 2 cœurs, la charge CPU est à surveiller avant de passer en IPS                                                                                                               |
| **WireGuard**                           | VPN pour accéder au homelab à distance de façon sécurisée                                                                                                                             | Bénéficie de l'AES-NI du processeur et de l'IPv4 fullstack                                                                                                                        |
| **Unbound**                             | Résolveur DNS intégré à OPNsense, utilisé comme serveur amont d'AdGuard/Pi-hole ou comme secours si le nœud Proxmox tombe                                                             | Évite que tout l'appartement perde la résolution DNS en cas de panne de Proxmox                                                                                                   |
| **IPv6**                                | Mise en service de l'IPv6 derrière la Freebox en bridge                                                                                                                               | Nécessite une délégation de préfixe configurée côté Freebox                                                                                                                       |
| **Suppression du contournement `cdce`** | Revenir au pilote `axge` si le bug n° 267514 est corrigé dans une future version de FreeBSD                                                                                           | Vérifier les notes de version d'OPNsense. Le contournement fonctionne bien en attendant                                                                                           |
| **Passage au 2,5 Gbps**                 | Exploiter pleinement le débit de la Freebox Pop                                                                                                                                       | Il faudrait faire évoluer ensemble la carte réseau LAN, le switch et le CPU du firewall                                                                                           |
| **Autorité de certification interne**   | Créer une autorité de certification sur OPNsense (*System → Trust*), émettre un certificat pour l'interface web et importer l'autorité dans les postes d'administration               | Supprime l'avertissement « Non sécurisé » du navigateur. Le chiffrement est déjà actif : seule l'identité du serveur n'est pas validée automatiquement                            |
| **SSH par clé**                         | Réactiver SSH sur le réseau de management uniquement, authentification par clé ed25519, connexion root et mots de passe interdits                                                     | Permet le copier-coller des commandes sans rouvrir de surface d'attaque significative                                                                                             |
| **Relais mDNS**                         | Permettre la diffusion depuis un téléphone (Chromecast, AirPlay) vers une TV placée dans un autre VLAN                                                                                | Ces protocoles fonctionnent uniquement à l'intérieur d'un même réseau : un relais mDNS (plugin OPNsense) est nécessaire pour les faire traverser les VLAN. Inutile pour l'instant |
| **VPN d'administration**                | N'autoriser l'accès à l'administration qu'à travers un tunnel WireGuard, même depuis le LAN                                                                                           | La clé privée, stockée sur le poste, identifie la machine elle-même, et non plus seulement la carte réseau du hub comme le fait la réservation DHCP                               |

---

## 🔀 Switch et VLAN


### 1. En bref

Le switch relie le firewall au reste de l'appartement et distribue les VLAN aux équipements. Il s'agit d'un **TP-Link TL-SG608E**, un switch 8 ports Gigabit de la gamme *Easy Smart*, compatible 802.1Q, acheté 30 €. Il est relié à OPNsense par un **trunk** sur le port 1 et distribue les six VLAN du plan d'adressage. Les trames non étiquetées qui arrivent du firewall sont isolées dans un **VLAN « trou noir »**, et les ports libres sont désactivés. Toute la configuration a été menée **sans jamais perdre l'accès à l'administration**, grâce à une méthode en quatre étapes. Un test a révélé une limite matérielle : l'interface d'administration du switch répond dans **tous** les VLAN. Elle a été mesurée, documentée et assumée.

---

### 2. Besoin et notions clés

#### 2.1 Pourquoi un switch manageable

En Router-on-a-Stick (section 3.5 du chapitre Firewall), le Tiny ne possède qu'un seul port côté réseau interne, `em0`, qui transporte les six VLAN sur un même câble. Il faut ensuite un équipement capable de **lire les étiquettes VLAN** et de **distribuer chaque VLAN aux bons ports** : le poste filaire dans le VLAN 20, le lab dans le VLAN 60, le point d'accès Wi-Fi avec plusieurs VLAN à la fois.

Un switch ordinaire, dit « non manageable », ne sait pas affecter un port à un VLAN. Tous les appareils branchés dessus se retrouveraient dans le même réseau, et la segmentation n'existerait plus qu'en théorie. D'où le choix d'un switch **manageable**, compatible avec la norme **802.1Q**, qui définit les étiquettes VLAN.

#### 2.2 Étiqueté, non étiqueté, non membre : ce qui sort d'un port

Pour chaque VLAN, le switch demande ce que fait chaque port. Ces trois réglages décident de ce qui **sort** d'un port :

| Réglage | Effet en sortie | Pour quels appareils |
|---|---|---|
| **Tagged** (étiqueté) | La trame sort **avec** son étiquette de VLAN | Les appareils qui comprennent les VLAN : OPNsense, Proxmox, le point d'accès Archer C7 |
| **Untagged** (non étiqueté) | La trame sort **sans** étiquette | Les appareils qui ignorent les VLAN : un PC, une imprimante |
| **Not Member** (non membre) | Le VLAN ne passe pas par ce port | — |

L'étiquette 802.1Q est un champ ajouté dans l'en-tête de la trame Ethernet, qui contient notamment le numéro du VLAN.

**À retenir :** l'étiquette sert à **transporter plusieurs VLAN sur un même câble**. On en a besoin vers les appareils qui gèrent plusieurs VLAN, et elle disparaît en sortie vers ceux qui n'en gèrent qu'un.

#### 2.3 Le PVID : ce qui entre sans étiquette

Le **PVID** (*Port VLAN ID*) est le VLAN attribué aux trames qui **entrent sans étiquette** sur un port. Une trame étiquetée annonce elle-même son VLAN. Une trame sans étiquette n'annonce rien, et c'est le PVID qui décide où elle va.

Exemple : le poste filaire branché sur le port 4 ne sait rien des VLAN et envoie des trames sans étiquette. Le PVID du port 4 vaut 20 : le switch les range dans le VLAN 20.

> [!IMPORTANT]
> **Piège classique sur ces switchs :** un port *access* doit être à la fois **Untagged** dans son VLAN **et** avoir ce VLAN pour PVID. Le premier réglage gère ce qui sort, le second ce qui entre. Avec un seul des deux, le trafic ne passe que dans un sens.

#### 2.4 Le trajet d'une trame

**Premier exemple : le poste filaire demande une page web.**

```mermaid
flowchart LR
    PC["Poste filaire"] -->|"sans étiquette"| P4["Port 4<br/>PVID 20"]
    P4 -->|"rangée dans<br/>le VLAN 20"| P1["Port 1<br/>trunk"]
    P1 -->|"étiquette 20"| FW["OPNsense<br/>interface USERS"]
```

1. Le PC ne connaît pas les VLAN : sa trame arrive **sans étiquette** sur le port 4.
2. Le PVID du port 4 vaut 20 : le switch la range dans le **VLAN 20**.
3. Pour la faire monter vers OPNsense, il l'envoie par le port 1, membre **étiqueté** du VLAN 20 : la trame part avec l'étiquette « 20 ».
4. OPNsense lit l'étiquette et remet la trame à son interface **USERS** (`vlan0.20`), qui applique ses règles de filtrage.
5. La réponse redescend étiquetée 20 par le port 1. Le switch la renvoie sur le port 4, où le VLAN 20 sort **sans étiquette** : le PC reçoit une trame normale, sans jamais avoir su qu'il était dans un VLAN.

**Deuxième exemple : un objet connecté en Wi-Fi** (configuration du point d'accès prévue dans le chapitre Wi-Fi).

```mermaid
flowchart LR
    IOT["Objet connecté<br/>SSID IoT"] -.->|"Wi-Fi"| AP["Archer C7"]
    AP -->|"étiquette 30"| P3["Port 3<br/>trunk"]
    P3 -->|"étiquette 30"| P1["Port 1<br/>trunk"]
    P1 -->|"étiquette 30"| FW["OPNsense<br/>interface IOT"]
```

Cette fois, c'est le point d'accès qui pose l'étiquette : il sait quel SSID l'objet utilise et étiquette la trame avec le VLAN 30. La trame garde son étiquette jusqu'au port 1, puis arrive dans l'interface IOT d'OPNsense. Elle ne peut jamais atterrir sur le port 4 : le VLAN 30 n'y passe pas.

#### 2.5 Un switch de couche 2 avec une adresse IP

Le switch est un équipement de **couche 2** : il commute des trames selon leur adresse MAC et leur VLAN, sans jamais router de paquets entre réseaux IP. Il faut distinguer deux plans :

- le **plan de données**, qui commute le trafic des utilisateurs, entièrement en couche 2 ;
- le **plan de gestion**, c'est-à-dire l'interface web servie par le processeur du switch. Il possède sa propre **pile IP** et une **adresse de gestion**, ici `10.0.10.2/24`.

Du point de vue du réseau, le plan de gestion se comporte comme un **hôte** raccordé au switch. Sa **passerelle par défaut** (`10.0.10.1`) ne lui sert qu'à joindre les réseaux distants : elle lui permet de répondre au poste d'administration en `10.0.20.50`, en renvoyant ses réponses vers OPNsense. Elle ne transforme pas le switch en routeur. Le routage entre VLAN reste entièrement assuré par OPNsense (Router-on-a-Stick).

Un **switch de couche 3** fonctionne différemment : il dispose d'une interface IP par VLAN (SVI, *Switch Virtual Interface*) et route lui-même le trafic entre VLAN.

Sur un switch d'entreprise, l'interface de gestion est rattachée à un **VLAN de management** précis. Sur le TL-SG608E, ce rattachement n'est pas configurable : la section 5.4 mesure ce que ça implique.

#### 2.6 Comment le poste d'administration joint le Management

Le poste d'administration (`10.0.20.50`, VLAN 20) et l'interface d'OPNsense (`10.0.10.1`, VLAN 10) ne sont pas dans le même réseau. Le poste ne lui parle donc pas directement : il passe par sa **passerelle**, qui est OPNsense lui-même.

1. Le poste veut joindre `10.0.10.1`. Il compare les deux adresses avec son masque `/24` et constate que `10.0.10.x` n'est pas son réseau `10.0.20.x`.
2. Il envoie donc le paquet à sa passerelle, `10.0.20.1`, l'adresse d'OPNsense dans le VLAN 20.
3. Le paquet traverse le switch dans le VLAN 20, monte par le trunk avec l'étiquette 20, et **entre dans OPNsense par l'interface USERS**.
4. OPNsense constate que `10.0.10.1` est une de ses propres adresses. Avant de répondre, il applique les **règles de l'interface USERS**, celle par laquelle le paquet est entré.
5. La réponse repart par le même chemin.

Le paquet n'a jamais voyagé dans le VLAN 10 : il est entré par le VLAN 20, et c'est le firewall qui a décidé de le laisser passer. Pour joindre le **switch** (`10.0.10.2`), le principe est le même, mais OPNsense **route** cette fois le paquet vers le VLAN 10 après avoir appliqué la règle. Le switch répond via sa propre passerelle, `10.0.10.1`.

Depuis le **port 5** (secours), le poste reçoit une adresse en `10.0.10.x` : il est dans le même réseau que `10.0.10.1` et `10.0.10.2`, et leur parle directement, sans passerelle. OPNsense applique alors les règles de l'interface MANAGEMENT.

> [!IMPORTANT]
> **OPNsense filtre à l'entrée.** Une règle se pose sur l'interface par laquelle le trafic *arrive*, pas sur celle vers laquelle il va.

---

### 3. Choix et alternatives écartées

#### 3.1 Le modèle : TL-SG608E

Le TL-SG608E appartient à la gamme *Easy Smart* de TP-Link, l'entrée de gamme des switchs manageables. Il offre ce dont le projet a besoin : 8 ports Gigabit, des VLAN 802.1Q avec un PVID par port, une interface web, et la possibilité de désactiver un port. Avec 6 ports utilisés, il laisse 2 ports de marge.

Les gammes supérieures (switchs *Smart*, ou administrés par un contrôleur) ajoutent notamment un **VLAN de management configurable**, l'administration en **HTTPS** et des comptes utilisateurs personnalisés. Elles ont été écartées pour leur prix : pour apprendre et mettre en œuvre les VLAN 802.1Q, l'entrée de gamme suffit, à condition d'en connaître les limites.

#### 3.2 Les limites de la gamme Easy Smart

| Limite                                     | Conséquence                                                                                                                 | Compensation                                                                               |
| ------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------ |
| Identifiant `admin` imposé, non modifiable | Un attaquant connaît déjà la moitié des identifiants (le même argument que contre `root`, section 5.7 du chapitre Firewall) | Mot de passe long et unique, stocké dans le gestionnaire de mots de passe                  |
| Interface web en **HTTP uniquement**       | Le mot de passe circule en clair sur le réseau                                                                              | Administration uniquement en filaire, depuis le port 5 ou depuis le poste d'administration |
| **VLAN de management non configurable**    | L'interface d'administration répond dans tous les VLAN (mesuré en section 5.4)                                              | Voir section 5.4                                                                           |
| Firmware d'usine (`1.0.0 Build 20221015`)  | Aucune version plus récente n'était publiée pour ce modèle au moment de la configuration                                    | Surveiller la page de support TP-Link (version matérielle V6)                              |

#### 3.3 Une adresse IP fixe pour le switch

Par défaut, le switch demande son adresse à un serveur DHCP, et prend `192.168.0.1` s'il n'en trouve pas. Le DHCP a été désactivé au profit d'une **adresse fixe**, `10.0.10.2`, conforme au plan d'adressage (adresses fixes de `.2` à `.49` pour l'infrastructure) :

- un équipement d'infrastructure doit être joignable à une adresse connue, même si le serveur DHCP est en panne ;
- un utilisateur du forum TP-Link a constaté qu'en DHCP, l'adresse obtenue par ce modèle **changeait selon les ports actifs** : le switch obtient son adresse dans le VLAN où sa demande aboutit. Avec une adresse fixe, ce comportement disparaît.

#### 3.4 Le retrait du VLAN 1 et le VLAN « trou noir »

**Pourquoi retirer le VLAN 1 ?** Au déballage, tous les ports sont dans le VLAN 1, sans étiquette. C'est un VLAN fourre-tout : tout port oublié dans la configuration y tombe. Le laisser circuler sur le trunk, c'est garder un réseau que personne ne surveille. Certaines attaques, comme le *VLAN hopping* par double étiquetage, s'appuient justement sur le VLAN non étiqueté d'un trunk.

**Que faire des trames sans étiquette du port 1 ?** Une fois le VLAN 1 retiré, OPNsense continue d'envoyer des trames sans étiquette sur le port 1 : celles de l'ancienne interface LAN `192.168.10.1`, notamment son serveur DHCP. Le PVID du port 1 décide où elles atterrissent :

| PVID du port 1 | Conséquence | Choix |
|---|---|---|
| 10 | Les trames de l'ancien LAN arrivent dans le Management : deux serveurs DHCP sur le même VLAN | ❌ |
| 1 | Comportement incertain d'un port qui n'est plus membre du VLAN de son PVID | ❌ |
| **999**, un VLAN « trou noir » dont le port 1 est le **seul membre** | Les trames entrent dans le VLAN 999 et n'ont aucune sortie | ✅ |

Un VLAN « trou noir » est une pratique courante en entreprise : on y range tout ce qui ne doit aller nulle part. Ce n'est pas un outil d'analyse : le switch jette ces trames sans rien enregistrer. L'analyse du trafic indésirable se fait sur OPNsense (journaux de filtrage, et plus tard Suricata).

> [!WARNING]
> Un VLAN « trou noir » doit n'avoir **qu'un seul membre**. Deux ports dans le même VLAN 999 pourraient communiquer entre eux : ce ne serait plus un trou noir (voir section 6).

#### 3.5 Les ports libres désactivés

Les ports 7 et 8 sont **désactivés** et laissés dans le VLAN 1, qui n'est plus relié à rien depuis son retrait du trunk. Un port libre et actif est une prise ouverte dans le réseau ; un port désactivé dans un VLAN isolé est doublement fermé. Un appareil branché dessus n'obtient même pas de lien (voyant éteint). C'est le même principe que le refus par défaut du firewall : **fermé tant qu'on n'a pas décidé d'ouvrir**. Pour utiliser un de ces ports, il suffira de l'activer et de lui attribuer un VLAN.

#### 3.6 L'ancienne interface LAN, conservée comme accès de secours

Côté OPNsense, l'interface LAN (`192.168.10.1`, non étiquetée sur `em0`) a été conservée. Grâce au VLAN 999, plus rien ne l'atteint à travers le switch : elle n'est joignable qu'en **débranchant le trunk et en branchant un PC directement sur `em0`**. Elle devient ainsi un accès de secours physique, en complément de la console du Tiny, sans rien exposer sur le réseau.

---

### 4. Achat

| Élément                                               | Prix     |
| ----------------------------------------------------- | -------- |
| TP-Link TL-SG608E (switch Easy Smart 8 ports Gigabit) | 30 €     |
| **Total**                                             | **30 €** |

<!-- Photos à ajouter (flouter l'adresse MAC sur l'étiquette) :
![Le TL-SG608E](photos/switch/tl-sg608e.jpg)
-->

**Identification du matériel.** L'étiquette sous le switch indique `UN/6.0` : **UN** désigne la version « universelle », vendue en Europe, et **6.0** la version matérielle (V6). C'est cette version qu'il faut sélectionner sur la page de support TP-Link pour toute mise à jour.

### 5. Mise en œuvre

> Procédure détaillée, pas à pas (en anglais) : [docs/03-switch-tl-sg608e.md](docs/03-switch-tl-sg608e.md)

#### 5.1 Méthode en quatre étapes

Le risque principal n'était pas sur le switch, mais sur OPNsense : l'accès d'administration passait par des trames **sans étiquette** (`192.168.10.1`), qui disparaissent du trunk au moment du retrait du VLAN 1. La règle suivie à chaque étape : **un chemin d'accès qui fonctionne doit toujours exister**, et un nouvel accès est testé avant que l'ancien soit retiré.

| Étape                                   | Description                                                                | Accès conservé pendant l'étape                             |
| --------------------------------------- | -------------------------------------------------------------------------- | ---------------------------------------------------------- |
| **1. Préparer OPNsense**                | Ouvrir un accès d'administration par le VLAN 10, sans toucher à l'existant | Accès LAN d'origine, inchangé                              |
| **2. Configurer le switch hors réseau** | Switch relié uniquement au PC                                              | Le switch n'est relié à rien : aucun risque pour le réseau |
| **3. Brancher et tester**               | Switch relié à OPNsense, nouveaux accès testés                             | Pont temporaire du VLAN 1 (ports 1 et 7) vers l'ancien LAN |
| **4. Retirer le VLAN 1**                | Trou noir, ports libres désactivés                                         | Port 5 et poste d'administration, validés à l'étape 3      |

Autre précaution : administrer **depuis un port qu'on ne modifie pas**. Pendant l'étape 2, le PC était branché sur le port 8, laissé intact ; pendant l'étape 4, sur le port 5.

#### 5.2 Étape 1 : préparer OPNsense

**Point de retour.** Snapshot ZFS `pre-switch` et export chiffré de la configuration, avant toute modification.

**L'écoute de l'interface web.** *Listen interfaces* passe de « LAN » à « **LAN et MANAGEMENT** » (*System → Settings → Administration*). USERS n'est volontairement **pas** sélectionnée : ce réglage ne dit pas *par où* le trafic peut arriver, mais *à quelles adresses* l'interface répond. Le poste d'administration, qui arrive par le VLAN 20, peut demander `10.0.10.1` ; ce sont les règles de filtrage qui décident s'il y a droit.

**Les alias** (*Firewall → Aliases*) donnent un nom aux adresses : les règles deviennent lisibles, et une adresse se modifie en un seul endroit.

| Nom | Type | Contenu | Description |
|---|---|---|---|
| `poste_admin` | Host(s) | `10.0.20.50` | Portable d'administration (hub USB-C, filaire) |
| `switch_mgmt` | Host(s) | `10.0.10.2` | Interface web du TL-SG608E |

**Les règles d'administration** (*Firewall → Rules*), toutes en *Pass*, sens entrant, IPv4, TCP, et **journalisées** :

| Interface | Source | Destination | Port | Description |
|---|---|---|---|---|
| MANAGEMENT | MANAGEMENT net | MANAGEMENT address | HTTPS (443) | Admin OPNsense depuis le VLAN 10 (secours, port 5) |
| USERS | `poste_admin` | MANAGEMENT address | HTTPS (443) | Admin OPNsense depuis le poste d'administration |
| USERS | `poste_admin` | `switch_mgmt` | HTTP (80) | Admin du switch depuis le poste d'administration |

*MANAGEMENT address* désigne uniquement `10.0.10.1`, alors que *This Firewall* couvrirait toutes les adresses d'OPNsense, `10.0.20.1` comprise. Aucune règle n'est nécessaire entre le port 5 et le switch : ils sont dans le même VLAN et se parlent directement.

**Deux conditions pour atteindre l'interface web.** L'interface doit **écouter** sur l'adresse demandée, et une **règle** doit autoriser la source sur l'interface d'arrivée. Résultat vérifié pendant les tests :

| Depuis | `192.168.10.1` | `10.0.10.1` | `10.0.20.1` |
|---|---|---|---|
| Ancien LAN (port 7, pendant la migration) | ✅ | ✅ La règle « LAN to any » autorise tout | ❌ |
| Management (port 5) | ❌ La règle n'autorise que *MANAGEMENT address* | ✅ | ❌ |
| Poste d'administration (`10.0.20.50`, port 4) | ❌ Aucune règle | ✅ | ❌ |

La colonne `10.0.20.1` est entièrement rouge pour une autre raison : l'interface web n'écoute pas sur USERS. Même une règle qui l'autoriserait ne servirait à rien. **L'écoute choisit les portes, les règles choisissent qui peut les franchir.**

#### 5.3 Étape 2 : configuration du switch hors réseau

**Première connexion.** Le switch est alimenté et relié uniquement au PC, sur le port 8. Sans serveur DHCP, il prend l'adresse `192.168.0.1` au bout d'une à deux minutes ; le PC reçoit une adresse fixe dans le même réseau (`192.168.0.10/24`, sans passerelle). Connexion à `http://192.168.0.1` : HTTPS n'existe pas sur ce modèle. L'identifiant `admin` n'étant pas modifiable, seul le mot de passe a été changé.

**Adresse IP définitive** (*System → IP Setting*) :

| Champ | Valeur |
|---|---|
| DHCP | Disable |
| IP Address | `10.0.10.2` |
| Subnet Mask | `255.255.255.0` |
| Default Gateway | `10.0.10.1` |

Après validation, le switch change d'adresse et la page cesse de répondre. Le PC prend alors l'adresse `10.0.10.200/24`, choisie **en dehors de toutes les plages** du plan d'adressage pour éviter tout conflit futur.

**Les VLAN** (*VLAN → 802.1Q VLAN*, après activation du mode 802.1Q). Les noms reprennent ceux d'OPNsense, pour que les deux équipements parlent la même langue :

| VLAN | Nom | P1 | P2 | P3 | P4 | P5 | P6 | P7 | P8 |
|---|---|---|---|---|---|---|---|---|---|
| 10 | MANAGEMENT | T | U | U | – | U | – | – | – |
| 20 | USERS | T | – | T | U | – | – | – | – |
| 30 | IOT | T | – | T | – | – | – | – | – |
| 40 | GUEST | T | – | T | – | – | – | – | – |
| 50 | SERVICES | T | T | – | – | – | – | – | – |
| 60 | LAB | T | T | – | – | – | U | – | – |

*T = Tagged (étiqueté), U = Untagged (non étiqueté), – = Not Member.* C'est le tableau des ports de la section 3.7 du chapitre Firewall, lu VLAN par VLAN au lieu de port par port.

**Les PVID** (*VLAN → 802.1Q PVID Setting*) :

| Port | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---|---|---|---|---|---|---|---|
| PVID | 1 *(999 à l'étape 4)* | 10 | 10 | 20 | 10 | 60 | 1 | 1 |

**L'ordre compte :** créer les VLAN, régler les PVID, puis seulement retirer les ports 2 à 6 du VLAN 1. Retirer un port du VLAN qui est encore son PVID peut être refusé. À ce stade, les ports 1, 7 et 8 restaient volontairement dans le VLAN 1, pour servir de pont avec l'ancien LAN pendant l'étape 3.

La configuration du switch a ensuite été sauvegardée (*System → System Tools → Backup and Restore*), puis stockée avec l'export d'OPNsense, hors du dépôt.

<!-- Captures à ajouter : pages 802.1Q VLAN et PVID (flouter l'adresse MAC si la page System Info apparaît) -->

#### 5.4 Le test de l'interface d'administration

Un utilisateur du forum TP-Link affirmait que l'administration des switchs Easy Smart est joignable depuis n'importe quel VLAN. Pour prouver ceci passons au test.  

**La méthode.** Le PC, toujours en `10.0.10.200/24`, a été branché successivement sur plusieurs ports. À chaque essai : vidage du cache ARP (`arp -d *`), pour que le PC redemande « qui a `10.0.10.2` ? » au lieu de réutiliser une réponse mémorisée, puis `ping -n 4 10.0.10.2` et ouverture de `http://10.0.10.2`.

| Port | VLAN d'arrivée du PC | Attendu si l'administration était confinée | Résultat |
|---|---|---|---|
| 8 | 1 | Répond (référence) | ✅ Répond |
| 5 | 10 (Management) | Répond | ✅ Répond |
| 4 | 20 (LAN) | Ne répond pas | ⚠️ **Répond** |
| 6 | 60 (Lab) | Ne répond pas | ⚠️ **Répond** |

**Conclusion : l'interface d'administration du switch répond dans tous les VLAN.** Le comportement décrit sur le forum est confirmé sur ce matériel (V6, firmware `1.0.0 Build 20221015`), et aucun réglage ne permet de le corriger.

**Ce que ça veut dire.** La séparation entre VLAN n'est **pas** remise en cause : un appareil du VLAN 30 ne peut toujours pas parler à un appareil du VLAN 10, puisque le switch ne route pas. Seule l'**interface d'administration du switch** est exposée. Pour l'atteindre, un attaquant devrait :

1. être déjà dans le réseau : un objet connecté piraté, un invité sur le Wi-Fi, une machine virtuelle du lab ;
2. modifier volontairement son adresse pour en prendre une en `10.0.10.x`. Avec son adresse normale, sa demande passe par OPNsense et elle est bloquée ;
3. trouver le mot de passe, sachant que l'identifiant `admin` est connu d'avance.

**Probabilité faible, impact fort :** prendre le contrôle du switch permettrait de modifier les VLAN et de défaire toute la segmentation.

| Compensation | Effet | Statut |
|---|---|---|
| Mot de passe long et unique | Rend l'étape 3 très difficile | ✅ |
| Sauvegarde de la configuration du switch | Restauration rapide en cas de modification | ✅ |
| Isolation des clients Wi-Fi invités | Un invité ne voit pas les autres clients. Ne protège pas le switch, mais réduit l'exposition générale | Chapitre Wi-Fi |
| Switch avec VLAN de management | Supprime le problème à la source | Perspective |

**Compromis assumé :** pour un switch à 30 € destiné à apprendre les VLAN, la limite est acceptée, documentée et compensée. L'essentiel est qu'elle a été **mesurée**, plutôt que supposée à partir de la fiche produit.

#### 5.5 Étape 3 : intégration et tests

**Branchement.** Le port Intel du Tiny (`em0`) est relié au port 1 du switch. À chaque changement de port, le PC renouvelle son adresse (`ipconfig /release` puis `ipconfig /renew`) : Windows ne remarque pas toujours qu'il a changé de réseau.

| Test | Port | Adresse obtenue | Résultat | Ce que ça prouve |
|---|---|---|---|---|
| A | 7 (pont VLAN 1) | `192.168.10.190` | ✅ `192.168.10.1`, `10.0.10.1` et le switch répondent | Le pont vers l'ancien LAN fonctionne : un accès sûr pour la suite |
| B | 5 (Management) | `10.0.10.134` | ✅ `10.0.10.1` et le switch répondent ; `192.168.10.1` refusé, comme prévu | Le trunk transporte le VLAN 10, le DHCP répond, la règle MANAGEMENT et l'écoute fonctionnent |
| C | 4 (LAN) | `10.0.20.50` (après correction, voir section 6) | ✅ `10.0.10.1` et le switch répondent ; `10.0.20.1` refusé | La réservation, le routage entre VLAN et le filtrage à l'entrée fonctionnent |
| D | — | — | ✅ Connexions visibles dans *Firewall → Log Files → Live View* | Les règles journalisent bien chaque accès d'administration |

Avant la correction de la réservation, le PC avait reçu une adresse dynamique sur le port 4, et **tout** lui était refusé : une machine quelconque du VLAN 20 ne peut pas joindre l'administration. Le test négatif a ainsi été validé, sans l'avoir prévu.

Internet n'était pas accessible depuis les nouveaux VLAN pendant ces tests, et c'était voulu : seuls les accès d'administration sont ouverts. La matrice des flux complète fera l'objet de la section 5.9 du chapitre Firewall.

#### 5.6 Étape 4 : retrait du VLAN 1

Réalisée depuis le port 5, sur `http://10.0.10.2`, après une sauvegarde de la configuration du switch :

1. création du VLAN 999 `BLACKHOLE`, avec le port 1 pour seul membre, non étiqueté ;
2. PVID du port 1 passé à **999** : le PVID change d'abord, la sortie du VLAN vient ensuite ;
3. retrait du port 1 du VLAN 1, qui ne contient plus que les ports 7 et 8 ;
4. vérification immédiate : le switch et `10.0.10.1` répondent toujours depuis le port 5 ;
5. désactivation des ports 7 et 8 (*Switching → Port Setting*).

**Configuration finale :**

| VLAN | Nom | Membres | Étiquetés | Non étiquetés |
|---|---|---|---|---|
| 1 | Default | 7-8 (désactivés) | — | 7-8 |
| 10 | MANAGEMENT | 1-3, 5 | 1 | 2-3, 5 |
| 20 | USERS | 1, 3-4 | 1, 3 | 4 |
| 30 | IOT | 1, 3 | 1, 3 | — |
| 40 | GUEST | 1, 3 | 1, 3 | — |
| 50 | SERVICES | 1-2 | 1-2 | — |
| 60 | LAB | 1-2, 6 | 1-2 | 6 |
| 999 | BLACKHOLE | 1 | — | 1 |

**Tests finaux :**

| Port | Attendu                                      | Résultat |
| ---- | -------------------------------------------- | -------- |
| 5    | `10.0.10.1xx`, OPNsense et switch joignables | ✅        |
| 4    | `10.0.20.50`, OPNsense et switch joignables  | ✅        |
| 7    | Voyant éteint, aucune adresse                | ✅        |

Les ports 2 et 3 (Proxmox et Archer C7) sont configurés mais **pas encore testés** : ils le seront dans les chapitres Proxmox et Wi-Fi, quand des appareils capables de gérer les étiquettes y seront branchés.

#### 5.7 Sauvegardes

| Sauvegarde | Moment |
|---|---|
| Snapshot ZFS `pre-switch` et export chiffré d'OPNsense | Avant l'étape 1 |
| Configuration du switch | Après la configuration des VLAN, puis avant et après l'étape 4 |
| Snapshot ZFS `switch-ok` et export chiffré d'OPNsense | Après les tests finaux |

Tous les fichiers de configuration sont stockés hors du dépôt GitHub.

### 6. Problèmes rencontrés et solutions

| Problème                                                    | Cause                                                                                                                                           | Solution                                                                                                      |
| ----------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| Règles d'administration classées en « règles flottantes »   | Champ *Interface (rule)* laissé vide : dans OPNsense 26.7, une règle sans interface devient flottante et s'applique à **toutes** les interfaces | Interface d'arrivée renseignée sur chaque règle (MANAGEMENT ou USERS) ; *Interface (origin)* laissé sur *any* |
| Réservation DHCP ignorée                                    | Adresse MAC saisie au format de Windows (tirets)                                                                                                | Saisie au format `aa:bb:cc:dd:ee:ff` (diagnostic détaillé ci-dessous)                                         |
| Erreur de conception évitée : ports 7 et 8 dans le VLAN 999 | Le VLAN 999 aurait eu trois membres : un PC branché sur le port 7 réactivé aurait rejoint l'ancien LAN et sa règle « LAN to any »               | Ports libres laissés dans le VLAN 1 isolé et désactivés ; le trou noir garde un seul membre                   |

**Pourquoi la règle flottante posait problème.** En flottante, la règle qui autorise `10.0.20.50` à joindre le switch s'appliquait quelle que soit l'interface d'arrivée. Un objet connecté du VLAN 30 qui se serait attribué l'adresse `10.0.20.50` serait passé. Rattachée à USERS, la même règle ne s'applique qu'au trafic qui arrive par le VLAN 20 : le trafic de l'objet connecté arrive par l'interface IOT, où aucune règle ne l'autorise.

#### La réservation DHCP ignorée : diagnostic complet

**1. Le symptôme.** Sur le port 4, le poste d'administration a reçu `10.0.20.134` au lieu de `10.0.20.50`. Ni OPNsense ni le switch n'étaient joignables.

**2. La localisation.** L'adresse reçue était bien en `10.0.20.x` : le VLAN 20, le trunk et le DHCP fonctionnaient. Le refus d'accès était lui aussi normal, puisque `10.0.20.134` n'est pas `poste_admin`. Le problème se limitait donc à la réservation.

**3. L'hypothèse.** Une réservation DHCP associe une adresse MAC à une adresse IP. Si le serveur ne reconnaît pas la MAC de la carte qui demande une adresse, il en distribue une dynamique.

**4. La vérification.** La MAC enregistrée dans *Services → Dnsmasq DNS & DHCP → Hosts* était la bonne, sans faute de frappe. Mais elle avait été copiée depuis `ipconfig`, au format de Windows, avec des **tirets** (`AA-BB-CC-DD-EE-FF`). Dnsmasq attend des **deux-points** (`aa:bb:cc:dd:ee:ff`). Dans la syntaxe de Dnsmasq, un tiret dans une adresse matérielle sert à indiquer un type de matériel : l'adresse était vraisemblablement mal interprétée.

**5. La correction.** MAC ressaisie au format `aa:bb:cc:dd:ee:ff`, ancien bail supprimé dans *Leases*, puis `ipconfig /release` et `ipconfig /renew` : le poste a reçu `10.0.20.50`, et tous les accès d'administration ont fonctionné.

**6. La preuve dans les journaux.** *Firewall → Log Files → Live View* permet de constater la différence : avec une adresse dynamique, les connexions vers `10.0.10.1:443` apparaissent en **rouge**, bloquées par le refus par défaut ; avec `10.0.20.50`, elles apparaissent en **vert**, avec le libellé de la règle « Admin OPNsense depuis le poste d'administration ». Même poste, même destination : seule l'adresse change.

<!-- Captures à ajouter : Live View avant / après la correction -->

**Leçon :** c'est une erreur **silencieuse** : aucun message, juste une réservation ignorée. Le format attendu d'une donnée compte autant que sa valeur.

---

### 7. Ce que j'ai appris

- **Mesurer plutôt que croire la fiche produit.** Le test de l'interface d'administration a transformé une affirmation de forum en fait établi, avec ses conséquences exactes.
- **L'étiquette sert à transporter plusieurs VLAN sur un même câble.** Elle est conservée vers les appareils qui gèrent plusieurs VLAN, et retirée vers ceux qui n'en gèrent qu'un.
- **Ce qui sort et ce qui entre sont deux réglages différents.** *Tagged* / *Untagged* décide de la sortie, le PVID de l'entrée. Un port access a besoin des deux.
- **OPNsense filtre à l'entrée.** Une règle se pose sur l'interface par laquelle le trafic arrive, et une règle sans interface s'applique partout.
- **L'écoute choisit les portes, les règles choisissent qui peut les franchir.** Les deux conditions sont nécessaires pour atteindre l'interface d'administration.
- **Un VLAN isole des appareils, pas forcément l'équipement qui les crée.** La segmentation tient, mais l'administration du switch reste joignable depuis tous les VLAN.
- **Toujours garder un chemin d'accès qui fonctionne.** Tester le nouvel accès avant de retirer l'ancien, et administrer depuis un port qu'on ne modifie pas.
- **Un test négatif vaut un test positif.** Vérifier qu'un accès est refusé (`10.0.20.1`, une adresse dynamique du VLAN 20) prouve que le filtrage fonctionne.
- **Une erreur peut être silencieuse.** Une MAC au mauvais format n'a déclenché aucun message : seuls les tests ont révélé le problème.
- **Un trou noir n'a qu'un seul membre.** Ajouter un port au VLAN 999 l'aurait transformé en passage vers l'ancien LAN.

---

### 8. Perspectives 🔭

| Évolution | Description | Point d'attention |
|---|---|---|
| **Matrice des flux** | Appliquer dans OPNsense les règles de la section 3.7 : DNS et NTP pour tous les VLAN, accès à Internet, flux entre VLAN | Chapitre Firewall, section 5.9 |
| **Tests des ports 2 et 3** | Valider les trunks vers Proxmox et l'Archer C7 | Chapitres Proxmox et Wi-Fi |
| **Isolation des clients Wi-Fi** | Empêcher les clients du SSID invités de communiquer entre eux | Chapitre Wi-Fi |
| **Switch avec VLAN de management** | Passer à un switch de gamme supérieure, avec VLAN de management configurable et HTTPS | Supprimerait la limite mesurée en section 5.4 |
| **Procédure de secours documentée** | Décrire et tester une fois l'accès par câble direct sur `em0` (ancienne interface LAN) | Pour ne pas la découvrir le jour d'une panne |
| **Mise à jour du firmware** | Surveiller la page de support du TL-SG608E (V6) | Aucune mise à jour publiée au moment de la configuration |
