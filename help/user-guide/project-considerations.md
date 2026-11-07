---
title: 'Teil 2: Überlegungen zum Projektumfang'
description: Erfahren Sie mehr über die Inhaltsstrategie, E/A-Schichten, Asset-Typen und Zielgruppensegmentierung in AEM Screens. Erfahren Sie mehr über Dayparting, Anforderungen an den Geschäftsbetrieb und Überlegungen zur Site-Bereitschaft.
contentOwner: jsyal
content-type: reference
topic-tags: digital-signage-networks-basics
products: SG_EXPERIENCEMANAGER/6.5/SCREENS
docset: aem65
feature: Overview
role: User, Developer
level: Beginner
exl-id: 7814ee96-9220-45b6-b56e-b48a9da9a319
TQID: 'https://experienceleague.adobe.com/KlRNE9SBHb1VaJJX2noHY-qzGoEOqFLKD22L3vDJ1K8'
product_v2:
  - id: a27b4747-2f72-4fb7-9936-be5d11dd2c4a
    internal-label: Experience Manager Screens
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
feature_v2:
  - id: ae478996-b206-4712-9b0c-dc78a2644453
    internal-label: Integrations
  - id: f18e6c98-d21a-4444-b84b-f327ce464de4
    internal-label: Integrations
  - id: b844878e-e10f-4719-b9dc-dd9b362335de
    internal-label: Configuration and administration
subfeature_v2:
  - id: d60b52d2-425a-4695-8bae-976f27c4fef5
    internal-label: Overview
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: fc314d1d-7cb9-4a38-8dbd-8f9b6478f40d
    internal-label: Content strategy
  - id: ff2b9b37-92e0-45fc-b853-379d44c08c89
    internal-label: Audience segmentation
source-git-commit: 6da8abce615318ac06ac4f2cf1c8c4576a3818dc
workflow-type: tm+mt
source-wordcount: '704'
ht-degree: 92%
---
# Teil 2: Überlegungen zum Projektumfang {#part-considerations-as-projects-are-scoped}

>[!IMPORTANT]
>Dieser Inhalt gilt für AEM On-Premise/AMS (AEM 6.5LTS und AEM 6.5). Informationen zu AEM as a Cloud Service Screens-Inhalten finden Sie im [AEM as a Cloud Service-Handbuch](https://experienceleague.adobe.com/de/docs/experience-manager-cloud-service/content/screens-as-cloud-service/overview/introduction).

Diese Seite enthält Teil 2 einer 5-teiligen Serie, der Team-Mitgliedern dabei hilft, Pre-Sales-Aspekte bei der Entwicklung erfolgreicher AEM Screens-Bereitstellungen besser zu verstehen.

## Überblick {#overview}

Das folgende Tutorial behandelt die Elemente, die bei der Projekterkundung identifiziert werden müssen. Es umfasst auch Beiträge von Stakeholdern zur Bewertung des Projekts und die notwendigen Vorbereitungen für ein angemessenes Design.

Die Hauptkomponenten eines Digital-Signage-Programms, die für eine erfolgreiche Bereitstellung erforderlich sind, sind:

* Inhaltsstrategie
* Anforderungen an den Geschäftsbetrieb
* Ermittlung der IT- und Netzwerkumgebung
* Audio-Video-Anforderungen
* Gerätespezifikation
* Site-Bereitschaft

>[!NOTE]
>
>Definieren Sie eine Inhaltsstrategie, die berücksichtigt, wie die Anwendung Software-, Hardware- und Konnektivitätsressourcen verwendet, um den beabsichtigten Wert erfolgreich bereitzustellen.

## Zusammenfassung der Projektüberlegungen in einem Projekt für Digital Signage {#summary-of-project-considerations-in-a-digital-signage}

Bei der Entwicklung einer Inhaltsstrategie sind verschiedene Aspekte zu beachten, darunter E/A-Schichten, Asset-Typen, Zielgruppensegmente und Dayparting-Anforderungen.

### E/A-Schichten {#i-o-layers}

Die bedingte Wiedergabe von Inhalten wird über die E/A-Steuerung gesteuert, die auf der Ermittlung der Zielgruppennähe basiert. Wenn beispielsweise ein Sensor räumliche Nähe erkennt, kann sich die Wiedergabe von „anziehenden“ oder passiven Inhalten in eine „aktive“ oder interaktive Wiedergabe ändern. Diese Funktionalität ist besonders hilfreich bei Anwendungen, bei denen die Bereitstellung von Inhalten auf der Grundlage von demografischen Daten gewünscht wird.

### Inhalts-Asset-Typen {#content-asset-types}

Achten Sie auf die folgenden Punkte, um die Absicht der Endkundin oder des Endkunden in Bezug auf Inhalts-Assets zu verstehen:

* Werden Inhalte aus Print-, TV- oder Web-Kampagnen wiederverwendet?
* Besteht der Inhalt aus statischen Bildern oder Vorlagen mit dynamisch bereitgestellten Komponenten?
* Werden Animationen als Video- oder HTML-Programme wiedergegeben?
* Gibt es Integrationen von Drittanbietern aus Abonnementdiensten für Inhalte, Social-Media- oder RSS-Aggregationsdiensten oder API-Aufrufen?
* Welche Anforderungen gelten für die Bildauflösung?
* Sind Screens-Standardseitenverhältnisse von 16:9 oder benutzerdefiniert? Hochformat oder Querformat?
* Werden aus mehreren Bildschirm bestehende Videowände benötigt? Falls ja, wie lauten die Konfigurationen?
* Sind Inhalte an operative oder Werbeeinnahmen gebunden, die Ausfallstrategien erfordern, um Ausfallzeiten zu vermeiden?

### Zielgruppensegmentierung, Dayparting {#audience-segmentation-day-parts}

Durch die Einbeziehung von Dayparting-Strategien können Endkundinnen und Endkunden ihren Inhalt segmentieren. Dies kann dabei helfen, Nachrichten zur richtigen Zeit an die richtige Zielgruppe zu senden. Diese Funktionalität ist besonders effektiv für Werbe- oder Einzelhandelsnetzwerke, in denen die gesamte Playlist von vielen Inhaltsanbietern gebildet wird.

### Anforderungen an den Geschäftsbetrieb {#business-operations-requirements}

Auch der Geschäftbetrieb ist bei der Diskussion der Inhaltsstrategie wichtig. Die Formalisierung der Support-Anforderungen der Endkundinnen und Endkunden hilft, mit den Erwartungen nach der Bereitstellung zurechtzukommen und sicherzustellen, dass der Support-Aufwand angemessen ermittelt wird.

### Audio-Video-Anforderungen {#a-v-requirements}

Montageszenarios müssen ebenso definiert werden, dazu Überlegungen zum Gerätezugriff für die Wartung von Geräten. Dies hat nicht nur Auswirkungen auf den Arbeitsaufwand bei der Erstinstallation und die Empfehlungen für die Geräte, sondern bestimmt auch den laufenden Service- und Support-Bedarf.

### Site-Bereitschaft {#site-readiness}

Der letzte Schritt im Pre-Sales-Prozess ist die Ermittlung der Site-Bereitschaft. Die Bereitschaft kann durch Begutachtungen der Site unterstützt werden, die Details zu Site, Projekt und Fortschritt erfassen. Die Site-Bereitschaft erfasst im Wesentlichen den aktuellen Zustand eines Standorts vor der Installation und zeigt alle Punkte auf, die die Kundin oder der Kunde vor dem Eintreffen des Technikpersonals vorbereiten oder ansprechen muss. Diese Checkliste umfasst typischerweise Aspekte wie Stromversorgung, Daten, Möbeltransport und Staubbeseitigung.

## Teil 2: Video-Tutorial zu Überlegungen zum Projektumfang {#part-video-tutorial-on-considerations-as-projects-are-scoped}

Im folgenden Tutorial erfahren Sie mehr über die Inhaltsstrategie, E/A-Schichten, Asset-Typen und Zielgruppensegmentierung. Erfahren Sie mehr über Tagesaufteilungen, Anforderungen an den Geschäftsbetrieb und Überlegungen zur Site-Bereitschaft.

### Überlegungen zum Projektumfang

>[!VIDEO](https://video.tv.adobe.com/v/3507223?captions=ger)

*Erfahren Sie mehr über die Inhaltsstrategie, E/A-Schichten, Asset-Typen und Zielgruppensegmentierung. Erfahren Sie mehr über Dayparting, Anforderungen an den Geschäftsbetrieb und Überlegungen zur Site-Bereitschaft.*

## Der nächste Schritt {#the-next-step}

Erfahren Sie mehr über Elemente, die bei der Projekterkundung identifiziert werden, sowie über Beiträge von Stakeholdern zur Bewertung des Projekts und Vorbereitung eines geeigneten Designs. Lernen Sie die wichtigsten Begriffe kennen, die in einem übergeordneten Projektplan verwendet werden. Dazu gehören Projektzyklus, Aktionen im Zusammenhang mit Hardware-Tests, Machbarkeitsstudien, Pilotprogramme und Rollouts.

Navigieren Sie zu **[Tests, POCs, Pilotprogramme und Rollouts](testing-pocs-pilots-rollouts.md)**, um weitere Informationen zu erhalten.

