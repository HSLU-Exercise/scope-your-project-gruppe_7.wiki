# 🌀 Release & Change Management

### 🎯 Zweck  
Diese Seite beschreibt die Prozesse, Methoden und Strategien rund um das **Release & Change Management** im Projekt **scope-your-project-gruppe-7**.  
Ziel ist es, konsistente, nachvollziehbare und automatisierte Release-Prozesse sicherzustellen,  
die Transparenz und Stabilität im Entwicklungszyklus gewährleisten.

---

## 🚀 Zielsetzung  

Das Release & Change Management regelt, **wie Änderungen geplant, getestet, freigegeben und dokumentiert** werden.  
Dadurch wird gewährleistet, dass jedes Release stabil, rückverfolgbar und technisch einwandfrei veröffentlicht werden kann.  

Im Fokus stehen:
- 🔁 **Kontrollierte Änderungen:** Minimierung von Risiken bei neuen Deployments  
- 🧩 **Automatisierte Prozesse:** Reduktion manueller Fehlerquellen  
- 📈 **Nachvollziehbarkeit:** Jede Änderung ist dokumentiert, versioniert und getestet  

---

## 🧭 Version Management  

### 🧮 Semantic Versioning  
Das Projekt folgt dem Prinzip des **Semantic Versioning (SemVer)** mit dem Schema `MAJOR.MINOR.PATCH`:
- **MAJOR:** inkompatible API-Änderungen  
- **MINOR:** neue Funktionen, die abwärtskompatibel sind  
- **PATCH:** reine Fehlerbehebungen  

> Beispiel: `v1.4.2` → Major-Version 1, Minor-Version 4, Patch 2  

### 🏷️ Tags & Releases  
Jede stabile Version erhält ein **GitHub-Tag**, das automatisch mit einem **Release** verknüpft ist.  
So lassen sich Änderungen und Artefakte leicht zurückverfolgen.  

**Automatisierung:**  
- GitHub Actions erzeugen automatisch neue Release Notes  
- Versionsnummern werden aus dem `CHANGELOG.md` übernommen  

---

## ⚙️ Change Control  

### 🧾 Changelog Automation  
Der **CHANGELOG.md** dokumentiert alle Änderungen nach dem Standard  
von [Keep a Changelog](https://keepachangelog.com/de/1.1.0/) und folgt dem Schema:  
- **Added:** Neue Features  
- **Changed:** Geänderte oder verbesserte Funktionen  
- **Fixed:** Fehlerbehebungen  
- **Removed / Deprecated:** Veraltete oder entfernte Funktionen  

> 💡 **Tipp:**  
> Änderungen sollten bereits beim Commit mit passenden Keywords (`Added`, `Changed`, `Fixed` …) dokumentiert werden.

### 🗓️ Release Scheduling  
- Wöchentliche Integrationstests auf dem Main-Branch  
- Monatliche stabile Releases  
- Hotfix-Releases bei kritischen Bugs jederzeit möglich  

### 📣 Kommunikation  
Stakeholder werden über GitHub-Notifications oder automatisierte Slack-Integrationen informiert.  
Release-Dokumentationen werden zentral im Wiki gepflegt.

---

## 🧠 Deployment Strategies  

### 🪜 Phased Deployment  
Neue Versionen werden schrittweise ausgerollt, um Risiken zu minimieren.  
Beispiel:  
1. Test-Environment  
2. Staging  
3. Production  

### 🎚️ Feature Flags  
Feature Flags ermöglichen es, neue Funktionen **selektiv zu aktivieren oder deaktivieren**,  
ohne neue Deployments auszulösen.  

### 🔁 Rollback-Mechanismen  
Im Fehlerfall kann über GitHub Actions automatisch ein **Rollback auf die letzte stabile Version** erfolgen.  
Damit bleiben Deployments sicher und kontrollierbar.

---

## 📊 Prozessübersicht (Diagramm)

```mermaid
flowchart LR
  A[💡 Commit / Merge] --> B[⚙️ CI/CD Pipeline]
  B --> C[🧾 Automated Tests]
  C --> D[🪜 Staging Deployment]
  D --> E[🚀 Production Release]
  E --> F[📄 Changelog Update]
  E --> G[🔙 Rollback Option]
