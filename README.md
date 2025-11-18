# Mini Cloud-Native App mit Docker Compose & Kubernetes

Anleitung: [Praxisprojekt: Von Docker Compose zu Kubernetes — Orchestrierung in Aktion](https://deluxe-utahraptor-24a.notion.site/A-Praxisprojekt-Von-Docker-Compose-zu-Kubernetes-Orchestrierung-in-Aktion-2a7965089da68023839ed5552f4c6f6a?pvs=74)

## Ausgangssituation

Stell dir vor, du arbeitest als **Cloud Engineer** in einem kleinen Start-up namens **MiniCloud**.  
Euer Ziel: Eine einfache, aber skalierbare **Webanwendung**, die später problemlos in der Cloud laufen kann.  

Euer Produkt besteht aus drei Komponenten:
- **Frontend** – eine kleine Website mit HTML & JavaScript  
- **Backend** – eine Python Flask API  
- **Datenbank** – eine MariaDB zur Speicherung von Nutzerdaten  

Zunächst soll alles lokal mit **Docker Compose** laufen.  
Danach migriert ihr die Anwendung in **Kubernetes**, um echte Cloud-Native-Konzepte wie **Pods**, **Deployments**, **Services**, **ConfigMaps** und **Secrets** zu erleben.

---

## Ziel

Am Ende dieses Projekts hast du:
- eine **funktionierende 3-Tier-Anwendung** mit Frontend, Backend & Datenbank,
- sie zuerst mit **Docker Compose** gestartet,
- und anschließend erfolgreich nach **Kubernetes migriert**.

Dabei lernst du zentrale DevOps- und Cloud-Grundlagen praxisnah kennen:
- Container-Orchestrierung  
- Service-Verbindungen in Kubernetes  
- Self-Healing und Skalierung  

---

## Schritte

###  **1. Projektvorbereitung**
- [x] Projektstruktur anlegen (`frontend`, `backend`, `docker-compose.yml`)
- [x] Flask-Backend mit MariaDB-Anbindung implementieren
- [ ] Einfaches HTML-Frontend mit API-Aufruf erstellen
- [ ] Dockerfiles für Backend & Frontend schreiben

---

### **2. Multi-Container-App mit Docker Compose**
- [ ] `docker-compose.yml` erstellen (Frontend, Backend, Datenbank)
- [ ] Anwendung mit `docker compose up -d --build` starten
- [ ] Test: `http://localhost:8080` → „Benutzer laden“ klicken
- [ ] Funktion prüfen und Daten aus der Datenbank abrufen

---

### **3. Kubernetes-Grundlagen verstehen**
- [ ] Wiederholung: Was sind Pods, Deployments, Services?
- [ ] Vergleich zu Docker Compose herstellen
- [ ] Kubernetes Dashboard oder Lens öffnen und Übersicht betrachten

---

### **4. Migration nach Kubernetes**
- [ ] Namespace erstellen (`namespace.yaml`)
- [ ] ConfigMap & Secret für App-Config & Passwörter anlegen
- [ ] Deployments & Services für DB, Backend & Frontend schreiben
- [ ] Backend und Frontend als lokale Images (`backend:v1`, `frontend:v1`) bauen
- [ ] Kubernetes-Manifeste anwenden (`kubectl apply -f ...`)
- [ ] Test: Zugriff über `http://localhost:30080`

---

### **5. Self-Healing beobachten**
- [ ] Mit `kubectl delete pod` einen Pod manuell löschen
- [ ] Beobachten, wie Kubernetes den Pod automatisch ersetzt
- [ ] Vergleich: Verhalten unter Docker Compose vs. Kubernetes

---

### **6. Abschluss & Reflexion**
- [ ] Unterschiede zwischen Docker Compose und Kubernetes diskutieren
- [ ] Vorteile deklarativer Systeme verstehen
- [ ] Ideen für Erweiterungen (Ingress, Monitoring, Autoscaling)

---

## Ergebnis

✅ Du hast eine vollständige, lauffähige **Mini Cloud-Native Anwendung** gebaut  
✅ Du verstehst, wie Container mit Kubernetes orchestriert werden  
✅ Du kannst erklären, warum Kubernetes in der Cloud unverzichtbar ist  

---

> **Bonus-Idee:**  
> Erweitere dein Setup um ein echtes Cloud Deployment (z. B. AWS EKS, Google GKE oder Azure AKS)  
> oder füge ein Ingress mit einer eigenen Domain hinzu.

---

**Tools:** Docker Desktop (mit aktiviertem Kubernetes), Lens, VS Code  


## Projekt-Struktur mit Anleitung
```
Kubernetes_App/
├── namespace.yml           # Kubernetes Namespace
├── configmap.yml          # Konfigurationsdaten
├── secret.yml             # Sensible Daten (verschlüsselt)
├── backend/
│   ├── Dockerfile
│   ├── deployment.yml
│   └── service.yml
├── frontend/
│   ├── Dockerfile
│   ├── deployment.yml
│   └── service.yml
└── db/
    ├── deployment.yml
    └── service.yml
```

## Schritt-für-Schritt Anleitung

### 1. Repository klonen
```bash
git clone https://github.com/MaxCloudHelden/Kubernetes_App.git
cd Kubernetes_App
```

### 2. Namespace erstellen

Der Namespace isoliert deine Anwendung von anderen Ressourcen im Cluster.
```bash
kubectl apply -f namespace.yml
```

**Überprüfen:**
```bash
kubectl get namespaces
```

Du solltest deinen neuen Namespace in der Liste sehen.

### 3. ConfigMap und Secret erstellen

ConfigMaps speichern Konfigurationsdaten, Secrets speichern sensible Informationen.
```bash
kubectl apply -f configmap.yml -f secret.yml
```

**Überprüfen:**
```bash
kubectl get configmaps -n 
kubectl get secrets -n 
```

### 4. Docker Images bauen

Baue die Docker Images für Backend und Frontend.
```bash
# Backend Image bauen
docker build -t backend:v1 ./backend/

# Frontend Image bauen
docker build -t frontend:v1 ./frontend/
```

**Überprüfen:**
```bash
docker images | grep -E "backend|frontend"
```

### 5. Datenbank deployen
```bash
kubectl apply -f db/deployment.yml -f db/service.yml
```

**Überprüfen:**
```bash
kubectl get pods -n 
kubectl get services -n 
```

Warte, bis der DB-Pod im Status "Running" ist.

### 6. Backend deployen
```bash
kubectl apply -f backend/deployment.yml -f backend/service.yml
```

**Überprüfen:**
```bash
kubectl get pods -n 
kubectl get services -n 
```

### 7. Frontend deployen
```bash
kubectl apply -f frontend/deployment.yml -f frontend/service.yml
```

**Überprüfen:**
```bash
kubectl get pods -n 
kubectl get services -n 
```

### 8. Anwendung testen

Sobald alle Pods im Status "Running" sind:
```bash
curl localhost:30080
```

Oder öffne im Browser: `http://localhost:30080`

## Nützliche Befehle

### Status überprüfen
```bash
# Alle Ressourcen anzeigen
kubectl get all -n 

# Pod-Details anzeigen
kubectl describe pod  -n 

# Pod-Logs anzeigen
kubectl logs  -n 

# In einen Pod einsteigen
kubectl exec -it  -n  -- /bin/sh
```

### Troubleshooting
```bash
# Pod-Status im Detail
kubectl get pods -n  -o wide

# Events anzeigen
kubectl get events -n  --sort-by='.lastTimestamp'

# Logs eines crashenden Pods
kubectl logs  -n  --previous
```

### Ressourcen löschen
```bash
# Einzelne Ressource löschen
kubectl delete -f 

# Kompletten Namespace löschen (inkl. aller Ressourcen)
kubectl delete namespace 
```

## Häufige Probleme

### Problem: Pod startet nicht

**Lösung:**
```bash
kubectl describe pod  -n 
kubectl logs  -n 
```

### Problem: Image Pull Error

**Lösung:** Stelle sicher, dass die Docker Images lokal verfügbar sind:
```bash
docker images
```

Bei Kubernetes mit Docker Desktop: Images müssen lokal gebaut sein oder `imagePullPolicy: Never` in den Deployments gesetzt sein.

### Problem: Service nicht erreichbar

**Lösung:** Überprüfe den Service-Type (NodePort, ClusterIP, LoadBalancer):
```bash
kubectl get svc -n 
