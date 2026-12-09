# 🖥️ Hyper-V — Virtualisation et création de machines virtuelles

Découverte de la virtualisation avec **Microsoft Hyper-V**, comparaison avec d'autres hyperviseurs, création de commutateurs virtuels, préparation d'un PC client et création d'une machine de référence pour le déploiement.

---

## 📑 Sommaire

1. [Les hyperviseurs](#-1-les-hyperviseurs)
2. [Gestionnaire de commutateur virtuel](#-2-gestionnaire-de-commutateur-virtuel)
3. [Créer les commutateurs virtuels](#-3-créer-les-commutateurs-virtuels)
4. [Créer un PC client](#-4-créer-un-pc-client)
5. [Préparer la machine de référence avec Sysprep](#-5-préparer-la-machine-de-référence-avec-sysprep)
6. [Créer les machines différenciées](#-6-créer-les-machines-différenciées)

---

## 🧩 1. Les hyperviseurs

Hyper-V (type 1 et type 2), Microsoft.

Quelques solutions de virtualisation à connaître :

- **Hyper-V** — solution de virtualisation Microsoft.
- **Proxmox VE** — hyperviseur de type 1 basé sur Linux (Debian), open source.
- **KVM** — solution de virtualisation open source sous Linux.
- **VMware ESXi** — hyperviseur de type 1, administrable notamment avec vCenter / vSphere.
- **VMware Workstation** — hyperviseur de type 2.

<p align="center"><img src="https://github.com/user-attachments/assets/4497a85d-e65e-4fcf-89d8-0f26dfef9eb2" width="780" alt="Capture de comparaison des solutions de virtualisation"/></p>

<p align="center"><img src="https://github.com/user-attachments/assets/280d48eb-be5c-46d5-babb-e731853628a9" width="760" alt="Capture Hyper-V"/></p>

<p align="center"><img src="https://github.com/user-attachments/assets/f5ea1ff5-4c58-44a2-a6b5-edc383ce066b" width="760" alt="Capture Hyper-V"/></p>

---

## 🌐 2. Gestionnaire de commutateur virtuel

Le **Gestionnaire de commutateur virtuel** permet de connecter les machines virtuelles entre elles, à l'hôte et éventuellement au réseau physique.

### Les trois types de commutateurs

| Type | Communication | Accès au réseau physique / Internet |
|---|---|---|
| **Externe** | La VM communique avec le réseau physique via la carte réseau de l'hôte (mode bridge). | Oui, selon le réseau physique. |
| **Interne** | L'hôte et les machines virtuelles peuvent communiquer entre eux. | Pas d'accès Internet automatique. |
| **Privé** | Seules les machines virtuelles connectées à ce commutateur peuvent communiquer entre elles. | Non ; l'hôte n'est pas connecté à ce réseau. |

<p align="center"><img src="https://github.com/user-attachments/assets/7137e9e8-307e-4c5b-8d12-105a989c40be" width="760" alt="Gestionnaire de commutateur virtuel Hyper-V"/></p>

---

## 🔌 3. Créer les commutateurs virtuels

**Créer 3 switchs (commutateurs virtuels)** selon les besoins du laboratoire.

<p align="center"><img src="https://github.com/user-attachments/assets/63b79023-145e-4c9b-92e3-4f7d84e0f9dd" width="740" alt="Création des commutateurs virtuels"/></p>

<p align="center"><img src="https://github.com/user-attachments/assets/53fefff9-77fe-4ef9-a4f3-c9049e566461" width="740" alt="Paramètres des commutateurs virtuels"/></p>

> 💡 Conseil : donner des noms explicites aux commutateurs (par exemple Externe, Interne et Privé) pour identifier rapidement le réseau auquel chaque VM est connectée.

---

## 💻 4. Créer un PC client

Créer une nouvelle machine virtuelle qui servira de PC client.

<p align="center"><img src="https://github.com/user-attachments/assets/590a9945-ae3d-416e-b220-5c81dc0619a5" width="780" alt="Assistant de création d'une machine virtuelle cliente"/></p>

### Étapes de création

1. Lancer l'assistant de création d'une nouvelle machine virtuelle.
2. **Toujours choisir Génération 2** pour ce laboratoire.
3. Cliquer sur **Suivant**.
4. Sélectionner la connexion réseau **Interne**.
5. Cliquer sur **Suivant**.
6. Sélectionner le fichier ISO maintenant ou le monter ultérieurement.
7. Continuer avec **Suivant** jusqu'à la fin de l'assistant.

<p align="center"><img src="https://github.com/user-attachments/assets/aef37421-c58f-4709-a691-b30e55a5d2e0" width="720" alt="Configuration de la machine virtuelle"/></p>

<p align="center"><img src="https://github.com/user-attachments/assets/68f0c8fb-d1fd-4a46-9ed1-9b141387de22" width="720" alt="Paramètres de la machine virtuelle"/></p>

<p align="center"><img src="https://github.com/user-attachments/assets/d2093961-cf3d-4786-b1f6-ea4727919683" width="720" alt="Paramètres complémentaires de la machine virtuelle"/></p>

**Et appliquer** les paramètres sélectionnés.

<p align="center"><img src="https://github.com/user-attachments/assets/ca9379c9-6037-41e3-9887-fd7008c361e9" width="700" alt="Application des paramètres"/></p>

<p align="center"><img src="https://github.com/user-attachments/assets/1f1bf0fc-28f3-40ba-acde-bb050994808d" width="780" alt="Machine virtuelle cliente"/></p>

---

## 🧰 5. Préparer la machine de référence avec Sysprep

La machine **Master** va servir de base pour déployer plusieurs serveurs :

- **SRV-DC1**
- **SRV-D2**
- **SRV-WDS**

L'installation est la même que pour les autres machines virtuelles, **sans ajouter le chemin supplémentaire** mentionné dans la procédure d'origine.

### Exécuter Sysprep

Exécuter **Sysprep en tant qu'administrateur**.

<p align="center"><img src="https://github.com/user-attachments/assets/6cbe3072-001a-4a95-ab56-2f77fdba9be3" width="430" alt="Exécution de Sysprep"/></p>

> ⚠️ Avant de généraliser une machine Master, vérifier qu'elle est prête à servir de modèle. Sysprep prépare Windows pour la duplication ; ne pas démarrer plusieurs clones issus d'une image non généralisée sans vérifier les paramètres adaptés à votre scénario de déploiement.

---

## 💾 6. Créer les machines différenciées

Pour créer les machines à partir de la machine de référence, choisir un disque virtuel **VHDX**, puis l'option **Différenciation**.

### Étapes

1. Choisir le type de disque **VHDX**.
2. Sélectionner **Différenciation**.
3. Donner un nom au disque.
4. Définir son emplacement.
5. Cliquer sur **Parcourir** pour sélectionner le disque parent (disque de la machine Master).
6. Terminer l'assistant.

<p align="center"><img src="https://github.com/user-attachments/assets/d8a026f4-c69c-4135-bc39-96b3e573795d" width="740" alt="Création d'un disque dur virtuel différencié"/></p>

> 💡 Un disque différencié dépend de son disque parent. Il faut conserver le disque parent à son emplacement et ne pas le modifier ou le supprimer tant que les disques enfants en dépendent.

---

## 🧠 L'essentiel à retenir

- **Hyperviseur :** logiciel ou plateforme qui permet d'exécuter des machines virtuelles.
- **Type 1 :** hyperviseur installé directement sur le matériel.
- **Type 2 :** hyperviseur exécuté au-dessus d'un système d'exploitation hôte.
- **Commutateur externe :** connecte les VM au réseau physique.
- **Commutateur interne :** permet les échanges entre l'hôte et les VM.
- **Commutateur privé :** permet les échanges uniquement entre les VM connectées.
- **Génération 2 :** génération de VM moderne basée sur UEFI.
- **Sysprep :** prépare Windows à être généralisé et déployé.
- **VHDX différencié :** disque enfant qui stocke les changements par rapport à un disque parent.

