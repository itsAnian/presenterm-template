---
title: "Template"  
author: "Author"  
theme:  
  override:  
    footer:  
      style: template  
      left: "Lecture"  
      center: "Template-Title"  
      right: "{current_slide} / {total_slides}"  
---

Image-support
===
![image:width:50%](./media/Hide-the-pain-Harold.jpg)

Gif-support
===
![image:width:70%](./media/never-rick-astley.gif)

Mermaid inline render
===
```mermaid +render
flowchart LR
    A([Start]) --> B{Eingeloggt?}
    B -- Ja --> C[Dashboard laden]
    B -- Nein --> D[Login anzeigen]
    C --> E[API anfragen]
    E -->|200 OK| F[Erfolg]
    E -->|4xx/5xx| G[Fehlerseite]
    D --> H[Passwort prüfen]
    H -->|OK| C
    H -->|Fehler| G

    subgraph Backend
      E
      I[(DB)]
      J[(Cache)]
    end

    C --> J
    J --> E
    E --> I

    %% Farb-Styles
    classDef primary fill:#1e90ff,stroke:#0b62c4,color:#fff;
    classDef success fill:#2ecc71,stroke:#1e8449,color:#fff;
    classDef warn fill:#f1c40f,stroke:#b7950b,color:#000;
    classDef danger fill:#e74c3c,stroke:#943126,color:#fff;
    classDef neutral fill:#95a5a6,stroke:#7f8c8d,color:#fff;

    %% Zuweisung
    class A,B,D,H neutral;
    class C,E primary;
    class F success;
    class G danger;
    class I,J warn;

    %% Kanten einfärben (Index = Reihenfolge der Kanten oben, beginnend bei 0)
    linkStyle 1 stroke:#2ecc71,stroke-width:2px; 
    linkStyle 2 stroke:#e74c3c,stroke-width:2px;
    linkStyle 4 stroke:#2ecc71,stroke-width:2px;
    linkStyle 5 stroke:#e74c3c,stroke-width:2px;
```

Code Execution
===

<!-- font_size: 1 -->
<!-- column_layout: [1, 1] -->
<!-- column: 0 -->
# Code that should be executed
```bash +exec +id:sysinfo
echo "=== System Info ==="
uname -a
echo ""
echo "=== Aktuelles Verzeichnis ==="
pwd
echo ""
echo "=== Dateien ==="
ls -lh
```

<!-- column: 1 --> 
# Output from the executed code (Ctrl + e)
<!-- snippet_output: sysinfo -->

