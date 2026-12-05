<a id="haut"></a>

<div align="center">

<h1>Sécurisation des communications entre microservices</h1>

<p>
  Une application PetClinic où chaque service vérifie qui l'appelle et avec quels droits (Zero Trust).<br>
  Projet DevSecOps, Ingénierie des Systèmes Sécurisés (ENSIAS, 2026-2027)<br><br>
  <a href="docs/preuves"><strong>Explorer les preuves »</strong></a>
</p>

</div>

<details>
  <summary>Sommaire</summary>
  <ol>
    <li><a href="#a-propos">À propos du projet</a>
      <ul>
        <li><a href="#objectif">L'objectif de sécurité</a></li>
        <li><a href="#architecture">Architecture</a></li>
        <li><a href="#technologies">Construit avec</a></li>
      </ul>
    </li>
    <li><a href="#demarrage">Démarrage</a></li>
    <li><a href="#utilisation">Utilisation</a></li>
    <li><a href="#pipeline">Pipeline DevSecOps</a></li>
    <li><a href="#arborescence">Arborescence</a></li>
    <li><a href="#avancement">Feuille de route</a></li>
    <li><a href="#limites">Limites</a></li>
    <li><a href="#equipe">Équipe</a></li>
    <li><a href="#remerciements">Remerciements</a></li>
  </ol>
</details>

<a id="a-propos"></a>

## À propos du projet

Dans une architecture microservices, protéger la porte d'entrée ne suffit pas : un service joignable
directement, ou un réseau interne compromis, permet de contourner la passerelle. Ce projet applique le
principe **Zero Trust** : chaque microservice exige une preuve d'**identité** et de **droits** avant de répondre.

Notre travail porte sur la **sécurité** et non sur le métier : l'application de départ est
[Spring PetClinic Microservices](https://github.com/spring-petclinic/spring-petclinic-microservices)
(voir les [remerciements](#remerciements)). Nous voulons pouvoir :

- authentifier l'utilisateur et lui accorder des droits selon son rôle ;
- authentifier le service appelant et refuser les appelants non autorisés ;
- le démontrer avec un scénario où **3 microservices** collaborent pour une seule requête ;
- contrôler le code et les dépendances automatiquement à chaque changement.

<a id="objectif"></a>

### L'objectif de sécurité

**Problème** : dans l'application de départ, n'importe qui peut lire et modifier les données, y compris en
appelant un service sans passer par la passerelle.

| Besoin | Choix |
|---|---|
| Identité de l'utilisateur | OAuth 2.0 / OpenID Connect avec Keycloak |
| Jeton porté entre services | JWT signé, validé par la passerelle **et** par chaque service |
| Identité du service appelant | mTLS avec une autorité de certification du projet (OpenSSL) |
| Autorisation de l'utilisateur | RBAC : rôles `viewer` (lecture) et `staff` (lecture et écriture) |
| Autorisation du service | liste blanche sur le CN du certificat client (`api-gateway`) |

**Avant / après**

| Domaine | Avant | Après |
|---|---|---|
| Authentification | aucune | JWT Keycloak obligatoire sur `/api/**` |
| Transport passerelle → services | HTTP en clair | mTLS (profil `tls`) |
| Appel direct à un service | accepté | jeton exigé, et certificat autorisé en mTLS |
| Actuator | tous les endpoints exposés | `health` et `info` seulement |
| Annuaire Eureka | ouvert | authentification HTTP Basic |
| Nouvelle tentative (`Retry`) | `POST` rejoué | `GET` seulement |
| Conteneur | exécuté en `root` | utilisateur non-root |
| Écriture d'une visite | entité liée à la requête (*mass assignment*) | DTO dédié |

L'« avant », observé sur notre état initial (le service répond sans passer par la passerelle) :

<div align="center">
  <img src="docs/preuves/p02-menace/03-contournement-gateway.png" width="500" alt="Avant : le service customers répond directement, sans aucune authentification">
</div>

<p align="right">(<a href="#haut">retour en haut</a>)</p>

<a id="architecture"></a>

### Architecture

```mermaid
flowchart TB
    client([Client curl / Postman])
    kc[Keycloak :8180<br/>jetons OIDC]
    gw[api-gateway :8080<br/>JWT + RBAC]
    eureka[(discovery-server :8761<br/>HTTP Basic)]

    subgraph services[Chaque service : mTLS + CN autorisé + JWT + RBAC]
        c[customers-service :8081]
        v[visits-service :8082]
        t[vets-service :8083]
    end

    client -->|1. demande un jeton| kc
    client -->|2. requête + jeton| gw
    gw -.->|clés publiques| kc
    gw -->|3. mTLS + jeton relayé| c
    gw -->|mTLS + jeton relayé| v
    gw -->|mTLS + jeton relayé| t
    services -.->|enregistrement| eureka
    gw -.->|découverte| eureka
```

**Ce que vérifie un service avant de répondre** (profil `tls`) :

```mermaid
flowchart LR
    a[Appel entrant] --> b{Certificat client<br/>signé par notre CA ?}
    b -->|non| x[Connexion TLS refusée]
    b -->|oui| c{CN dans la<br/>liste blanche ?}
    c -->|non| y[403]
    c -->|oui| d{JWT valide ?}
    d -->|non| z[401]
    d -->|oui| e{Rôle suffisant ?}
    e -->|non| f[403]
    e -->|oui| g[Réponse du service]
```

**Scénario de démonstration** : `GET /api/gateway/owners/{id}/dossier` rassemble le propriétaire et ses
animaux (`customers`), les visites (`visits`) et les vétérinaires (`vets`).

<div align="center">
  <img src="docs/preuves/p07-dossier/05-sequence.png" width="800" alt="Diagramme de séquence du dossier propriétaire">
</div>

<p align="right">(<a href="#haut">retour en haut</a>)</p>

<a id="technologies"></a>

### Construit avec

![Java](https://img.shields.io/badge/Java_17-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![Spring Security](https://img.shields.io/badge/Spring_Security-6DB33F?style=for-the-badge&logo=springsecurity&logoColor=white)
![Spring Cloud](https://img.shields.io/badge/Spring_Cloud-6DB33F?style=for-the-badge&logo=spring&logoColor=white)
![Keycloak](https://img.shields.io/badge/Keycloak-4D4D4D?style=for-the-badge&logo=keycloak&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white)
![OpenSSL](https://img.shields.io/badge/OpenSSL-721412?style=for-the-badge&logo=openssl&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![SonarCloud](https://img.shields.io/badge/SonarCloud-F3702A?style=for-the-badge&logo=sonarcloud&logoColor=white)

Aussi : JUnit, JaCoCo, CycloneDX (SBOM) et Dependabot.

<p align="right">(<a href="#haut">retour en haut</a>)</p>

<a id="demarrage"></a>

## Démarrage

### Prérequis

Git Bash (Windows), Linux ou macOS, avec `git`, un JDK 17 ou 21, Docker (pour Keycloak), `openssl`,
`keytool` et `curl`.

### Installation

```bash
git clone https://github.com/DevSecOps-ENSIAS/petclinic-security-automation.git
cd petclinic-security-automation
./mvnw -B clean package
docker compose -f docker-compose.security.yml up -d    # Keycloak sur le port 8180
```

### Lancement avec mTLS

```bash
export PKI_PASS='un-mot-de-passe-local'    # ne jamais le committer
./scripts/pki/generate.sh                  # CA et certificats dans secrets/
./scripts/dev-start.sh tls                 # annuaire, 3 services, passerelle
```

Sans mTLS (JWT et RBAC seulement) : `./scripts/dev-start.sh`.

> Le fichier `docker-compose.yml` vient du projet d'origine et utilise ses images publiques : il ne
> contient **pas** nos protections. Pour la version sécurisée, utiliser les commandes ci-dessus.

<p align="right">(<a href="#haut">retour en haut</a>)</p>

<a id="utilisation"></a>

## Utilisation

**Commande unique de contrôle** (jetons, RBAC, dossier, durcissement, mTLS) :

```bash
./scripts/security-smoke.sh
```

Comptes de démonstration (mode développement uniquement) :

| Utilisateur | Mot de passe | Rôle |
|---|---|---|
| `alice` | `alice-pass` | `staff` |
| `bob` | `bob-pass` | `viewer` |
| `carol` | `carol-pass` | aucun |

Obtenir un jeton puis appeler le scénario :

```bash
TOKEN=$(curl -s -X POST http://localhost:8180/realms/petclinic/protocol/openid-connect/token \
  -d grant_type=password -d client_id=petclinic-cli -d username=alice -d password=alice-pass \
  | sed -E 's/.*"access_token":"([^"]+)".*/\1/')

curl -H "Authorization: Bearer $TOKEN" http://localhost:8080/api/gateway/owners/1/dossier
```

Résultats attendus via la passerelle :

| Requête | Sans jeton | `carol` | `bob` | `alice` |
|---|---|---|---|---|
| `GET /api/**` | 401 | 403 | 200 | 200 |
| `POST`, `PUT`, `DELETE /api/**` | 401 | 403 | 403 | autorisé |

Résultats attendus en appel direct à un service (profil `tls`) :

| Appel | Résultat |
|---|---|
| sans certificat client | connexion refusée |
| certificat `api-gateway`, sans jeton | 401 |
| certificat `api-gateway` + jeton d'`alice` | 200 |
| certificat `rogue-client` + jeton d'`alice` | 403 |

La matrice des droits, vérifiée avec `curl` :

<div align="center">
  <img src="docs/preuves/p05-jwt-rbac/01-matrice.png" width="700" alt="Réponses 401, 403, 200, 403 et 201 selon le jeton">
</div>

Arrêt : `./scripts/dev-stop.sh` (sous Windows, ce script arrête **tous** les processus Java).

<p align="right">(<a href="#haut">retour en haut</a>)</p>

<a id="pipeline"></a>

## Pipeline DevSecOps

À chaque `push` ou *pull request* sur `main` et `dev` ([workflow](.github/workflows/deploy.yml)) :

```mermaid
flowchart LR
    a[Push / PR] --> b[Build et tests<br/>JDK 17 et 21]
    b --> c[Couverture JaCoCo<br/>+ SBOM CycloneDX]
    c --> d[SonarCloud<br/>Quality Gate]
    d --> e[Semgrep<br/>SAST]
    e --> f[Trivy<br/>dépendances, secrets, config]
```

SonarCloud, Semgrep et Trivy (vulnérabilités critiques corrigeables) sont **bloquants** ; ces trois analyses
tournent sur JDK 21. Les actions GitHub sont épinglées par SHA et Dependabot propose les mises à jour.

<div align="center">
  <img src="docs/preuves/bonus-ci/02-run-actions.png" width="800" alt="Exécution GitHub Actions réussie sur JDK 17 et 21">
</div>

<p align="right">(<a href="#haut">retour en haut</a>)</p>

<a id="arborescence"></a>

## Arborescence

| Dossier | Contenu |
|---|---|
| `spring-petclinic-security/` | **notre module** : rôles Keycloak, règles RBAC, identité du service |
| `spring-petclinic-api-gateway/` | passerelle : JWT, client mTLS, scénario « dossier » |
| `spring-petclinic-customers-service/` | propriétaires et animaux |
| `spring-petclinic-visits-service/` | visites |
| `spring-petclinic-vets-service/` | vétérinaires |
| `spring-petclinic-discovery-server/` | annuaire Eureka protégé |
| `keycloak/` | realm importé automatiquement |
| `scripts/` | PKI, démarrage, arrêt, contrôle de sécurité |
| `.github/` | CI et Dependabot |
| `docs/preuves/` | captures par phase |
| `rapport/` | notes du rapport |

Les dossiers `config-server`, `genai-service` et `admin-server` du projet d'origine sont conservés sur le
disque mais **exclus du build**.

<a id="avancement"></a>

## Feuille de route

- [x] Modèle de menace (STRIDE, DREAD)
- [x] CI, qualité et sécurité de la chaîne logicielle
- [x] PKI avec OpenSSL
- [x] Keycloak (OIDC)
- [x] JWT et RBAC dans la passerelle et les services
- [x] TLS, mTLS et liste blanche des appelants
- [x] Scénario « dossier » sur 3 microservices
- [x] Durcissement (Actuator, Eureka, Retry)
- [x] Tests de sécurité et script de contrôle

<p align="right">(<a href="#haut">retour en haut</a>)</p>

<a id="limites"></a>

## Limites

- Projet pédagogique, **pas prêt pour la production**.
- Certificats d'une autorité locale, sans rotation automatique.
- Keycloak en mode `start-dev` et mots de passe de démonstration.
- Le mTLS couvre les appels vers les 3 services ; le client → passerelle et Eureka restent en HTTP en local.
- Eureka utilise des identifiants statiques en HTTP Basic.
- L'interface web n'a pas de connexion : elle ne peut plus lire les données protégées.
- Grafana en accès anonyme (hors périmètre, non traité).

<p align="right">(<a href="#haut">retour en haut</a>)</p>

<a id="equipe"></a>

## Équipe

<a href="https://github.com/atkoussama"><img src="https://github.com/atkoussama.png?size=64" width="48" height="48" alt="Photo GitHub d'Oussama" align="middle"></a>&nbsp; <a href="https://github.com/atkoussama"><strong>Oussama Ait Elkabir</strong></a>

<a href="https://github.com/Akram-Alm"><img src="https://github.com/Akram-Alm.png?size=64" width="48" height="48" alt="Photo GitHub d'Akram" align="middle"></a>&nbsp; <a href="https://github.com/Akram-Alm"><strong>Akram AL OUMAMI</strong></a>

<p align="right">(<a href="#haut">retour en haut</a>)</p>

<a id="remerciements"></a>

## Remerciements

- L'application est **importée et adaptée** du dépôt public
  [spring-petclinic/spring-petclinic-microservices](https://github.com/spring-petclinic/spring-petclinic-microservices)
  (licence [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0)). Merci à ses auteurs : notre contribution
  porte sur la sécurisation et l'automatisation décrites ci-dessus.

<p align="right">(<a href="#haut">retour en haut</a>)</p>
