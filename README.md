# DON Infra

Deze repository bevat alle Kubernetes-manifesten voor [developer.overheid.nl](https://developer.overheid.nl).

## Applicaties

Het project is opgedeeld in meerdere applicaties. Elke applicatie heeft een eigen namespace per omgeving (`tn-don-<app>-test` / `tn-don-<app>-prod`):

| Applicatie | Componenten | Hostnamen (prod) |
| --- | --- | --- |
| [api](./apps/api/) | APISIX-routes (`ApisixRoute`), OPA, api-register, register-site, tools, schema-register, schema-register-site, skills-register, skills-register-site | `api`, `apis`, `schemas`, `skills` |
| [auth](./apps/auth/) | Keycloak | `auth` |
| [db](./apps/db/) | Postgres (CloudNativePG) | — |
| [frontend](./apps/frontend/) | developer.overheid.nl | `developer.overheid.nl` |
| [oss](./apps/oss/) | oss-register, oss-register-site, oss-crawler; ort-runner (alleen test) | `oss` |
| [search](./apps/search/) | Typesense | `search` |
| [static](./apps/static/) | static, source-meta | `static` |
| [monitoring](./apps/monitoring/) | Grafana-dashboards, opgenomen in `api/overlays/prod` (alerting staat ook daar) | `api` (prod) |

De APISIX-gateway draait in de namespace `apisix` en wordt beheerd door Digilab. DON beheert de `ApisixRoute`-, `ApisixUpstream`- en `ApisixPluginConfig`-objecten in `tn-don-api-<omgeving>`, met de IngressClass `apisix-don-<omgeving>`. Lokaal draait APISIX nog in het eigen cluster (`apps/api/overlays/local`).

### Huidige indeling

```mermaid
flowchart LR
  user([Gebruiker / client]) --> istio[istio-gateway<br/>ListenerSet tn-don]

  subgraph gw [apisix — beheerd door Digilab]
    apisix[APISIX]
  end

  subgraph api [tn-don-api]
    opa[OPA]
    apireg[api-register]
    regsite[register-site]
    tools[tools]
    schemareg[schema-register]
    schemasite[schema-register-site]
    skillsreg[skills-register]
  end

  subgraph oss [tn-don-oss]
    ossreg[oss-register]
    osssite[oss-register-site]
    crawler[oss-crawler]
    ort[ort-runner<br/><i>alleen test</i>]
  end

  subgraph auth [tn-don-auth]
    keycloak[Keycloak]
  end

  subgraph db [tn-don-db]
    postgres[(Postgres)]
  end

  subgraph search [tn-don-search]
    typesense[Typesense]
  end

  subgraph static [tn-don-static]
    staticsvc[static]
    sourcemeta[source-meta]
  end

  subgraph frontend [tn-don-frontend]
    site[developer.overheid.nl]
  end

  istio --> apisix
  istio --> regsite
  istio --> schemasite
  istio --> osssite
  istio --> keycloak
  istio --> typesense
  istio --> staticsvc
  istio -->|/schemas, behalve /schemas/self en *.schema.json| sourcemeta
  istio --> site

  apisix --> opa
  opa --> keycloak
  apisix --> apireg
  apisix --> tools
  apisix --> ossreg
  apisix --> skillsreg

  regsite --> apisix
  apireg --> tools
  apireg --> typesense
  tools --> keycloak

  schemareg --> sourcemeta

  osssite --> ossreg
  crawler --> ossreg
  ort --> ossreg
  ort --> keycloak

  keycloak --> postgres
  apireg --> postgres
  ossreg --> postgres
  schemareg --> postgres
  skillsreg --> postgres
  skillsreg -->|harvest| github[(GitHub)]
```

## Keycloak-beheer

De admin-console van Keycloak en de realm `master` zijn niet publiek bereikbaar.
De HTTPRoute in [`apps/auth/overlays/<omgeving>/http-route.yaml`](./apps/auth/overlays/prod/http-route.yaml)
laat van buiten alleen deze paden door:

| Pad | Waarvoor |
|---|---|
| `/realms/don` | Login, tokens en introspectie (apps, OPA, tools, crawler) |
| `/resources` | Opmaak van de login- en accountpagina's |

Alle andere paden geven een 404, ook `/admin/master/console`, `/realms/master`
en de admin-API (`/admin/realms/don`). OPA en tools praten met de admin-API via
de interne service-URL (`http://don-auth-keycloak.tn-don-auth-<omgeving>`).

Voor beheer gebruik je een port-forward:

```bash
# Prod
kubectl -n tn-don-auth-prod port-forward svc/don-auth-keycloak 8080:80

# Test
kubectl -n tn-don-auth-test port-forward svc/don-auth-keycloak 8080:80
```

Open daarna <http://localhost:8080/admin/> en log in met de admin-gebruiker.
Dat werkt omdat `KC_HOSTNAME_ADMIN=http://localhost:8080` en de realm `master`
`frontendUrl=http://localhost:8080` heeft. De issuer van de realm `don` staat
vast op de publieke hostname (`KC_HOSTNAME`, `KC_HOSTNAME_STRICT=true`).

Heb je van buiten een extra pad nodig, bijvoorbeeld voor een nieuwe realm?
Voeg dan een `PathPrefix`-match toe aan de HTTPRoute van prod en test.

## SOPS-sleutels

Alle secrets zijn [versleuteld met SOPS](https://digilab.overheid.nl/docs/digilab-onboarding/#secret-encryption).

Elke namespace heeft een post-quantum age-sleutel. [`.sops.yaml`](.sops.yaml) koppelt elke map
`apps/<app>/overlays/<test|prod>/` aan twee sleutels:

- de publieke sleutel van de namespace `tn-don-<app>-<test|prod>`;
- de offline break-glass-sleutel van digikluster.

Je hoeft de sleutels dus niet zelf op te geven. Je hebt sops 3.12 of hoger nodig, en age 1.3
of hoger.

## Secrets aanmaken

Maak een sjabloonbestand voor een secret in de map van de app en de omgeving:

```bash
kubectl create secret generic <SECRET> \
--from-literal=<KEY>=<VALUE> \
--dry-run=client \
-o yaml > apps/<app>/overlays/<test|prod>/<SECRET>.yaml
```

Versleutelen:

```bash
sops --encrypt --in-place apps/<app>/overlays/<test|prod>/<SECRET>.yaml
```

Een nieuwe namespace heeft ook een nieuwe regel in `.sops.yaml` nodig. De publieke sleutel
krijg je van Digilab.

## Nieuw schema aanmaken

Om een nieuw schema in de Postgres-database aan te maken, kan de `digilab` gebruiker het volgende commando gebruiken:

```bash
CREATE USER don_auth_adm WITH PASSWORD 'psw1';
CREATE USER don_auth_dml WITH PASSWORD 'psw2';
GRANT don_auth_adm TO digilab;
CREATE SCHEMA don_auth AUTHORIZATION don_auth_adm;
GRANT CONNECT ON DATABASE don TO don_auth_adm;
GRANT SELECT, INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA don_auth TO don_auth_dml;

ALTER USER don_auth_adm SET SEARCH_PATH TO don_auth, public;
ALTER USER don_auth_dml SET SEARCH_PATH TO don_auth, public;
```

## Lokaal draaien

Zo draai je alle apps lokaal voor sneller experimenteren, zonder dat je de test-omgeving nodig hebt.

### Vereisten

| Tool | Installatie |
| --- | --- |
| [Docker Desktop](https://www.docker.com/products/docker-desktop/) + [Kind](https://kind.sigs.k8s.io/) | zie hieronder |
| `bash` | macOS Terminal of op Windows via Git Bash / WSL |
| `kubectl` | `brew install kubectl` / `choco install kubernetes-cli` |
| `flux` CLI | `brew install fluxcd/tap/flux` / `choco install flux` |
| `kustomize` | `brew install kustomize` / `choco install kustomize` |
| `jq` | `brew install jq` / `choco install jq` |
| [`task`](https://taskfile.dev) | `brew install go-task` / `choco install go-task` |

### Cluster opzetten

```bash
# 1. Start Docker Desktop
# 2. Maak daarna een lokale Kind-cluster aan
kind create cluster --name don-local
```

De standaard `CONTEXT` in `Taskfile.yaml` staat al op `kind-don-local`. Alleen als je lokaal een andere clusternnaam gebruikt, moet je die variabele aanpassen:

```yaml
vars:
  CONTEXT: kind-don-local
```

Gebruik lokaal standaard port-forwards in plaats van ingress-hostnamen. Dat werkt hetzelfde op Mac en Windows.
Voer de tasks op Windows uit vanuit Git Bash of WSL; de scripts en commands in deze repository gaan uit van een POSIX-shell.

### Eerste keer opzetten

```bash
# 1. Flux installeren op de lokale cluster + namespaces aanmaken
task local:setup

# 2. Pas de lokale *.yaml bestanden in overlays/local/ handmatig aan
# → Dummy-gegevens zijn prima zolang je alleen de lokale setup wilt starten
#   en niet alle externe koppelingen echt hoeft te testen

# 3. Optioneel: haal actuele secrets/configs op uit test
task local:secrets:from-cluster TEST_CONTEXT=<naam-test-context>
```

### Deployen en testen

```bash
# Preview wat er deployed wordt
task local:diff

# Alles deployen
task local:apply

# Of per namespace:
task local:apply:api
task local:apply:auth
task local:apply:frontend
task local:apply:search
task local:apply:static
task local:apply:oss
```

Port-forwards per service:

```bash
task local:forward          # Apisix gateway :9080, admin :9180
task local:forward:auth     # Keycloak :8080
task local:forward:frontend # Frontend :3000
task local:forward:api-register-site # API register site :4321
task local:forward:schemas  # Schema register :8000
task local:forward:static   # Static :8081
task local:forward:oss      # OSS register site :4322
task local:forward:search   # Typesense :8108

# Optioneel: alleen een minimale OPA demo-route inladen
task local:apisix:opa-demo:configure
```

Standaard lokale endpoints (via port-forward):

| Service | URL |
| --- | --- |
| Frontend | [http://localhost:3000](http://localhost:3000) |
| Apisix gateway | [http://localhost:9080](http://localhost:9080) |
| Apisix admin | [http://localhost:9180](http://localhost:9180) |
| API register site | [http://localhost:4321](http://localhost:4321) |
| Auth (Keycloak) | [http://localhost:8080](http://localhost:8080) |
| Search | [http://localhost:8108](http://localhost:8108) |
| Schema register | [http://localhost:8000](http://localhost:8000) |
| Static | [http://localhost:8081](http://localhost:8081) |
| OSS register site | [http://localhost:4322](http://localhost:4322) |

Optioneel: de `*.k8s.orb.local` hostnamen in de lokale overlays zijn alleen bruikbaar als je zelf een lokale ingress/DNS-oplossing hebt die die hostnamen resolve't. Dat is geen onderdeel van de standaard lokale setup.

### Opruimen

```bash
# Volledige lokale Kind-cluster verwijderen
task local:teardown

# Alleen de lokale namespaces verwijderen, maar de cluster laten bestaan
task local:teardown:namespaces
```

Opnieuw lokaal testen vanaf een schone omgeving:

```bash
task local:teardown
kind create cluster --name don-local
task local:setup
task local:apply
```

### Alle beschikbare tasks

```bash
task --list
```

### Cluster inspecteren

**Snel via kubectl:**

```bash
# Werkt de cluster?
kubectl get nodes

# Alle pods in alle namespaces
kubectl get pods -A

# Pods in één namespace
kubectl get pods -n tn-don-api

# Logs van een pod bekijken
kubectl logs -n tn-don-api <pod-naam>

# Beschrijving van een pod (handig bij CrashLoopBackOff etc.)
kubectl describe pod -n tn-don-api <pod-naam>
```

**Aanbevolen: K9s** — terminal UI die je cluster live laat zien

```bash
brew install k9s   # of: choco install k9s
k9s                # opent direct in je huidige kubectl context
```

In K9s navigeer je met de pijltjestoetsen, `enter` om in te zoomen, `esc` om terug te gaan, `l` voor logs, `d` voor describe en `:` om te wisselen van resource type (bijv. `:pods`, `:namespaces`, `:helmreleases`).
