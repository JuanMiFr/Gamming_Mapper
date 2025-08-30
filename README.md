# Gamming_Mapper
flowchart TD
    A[🎮 Contrôleur Mamba One<br/>(USB / Bluetooth HID)] --> B[📡 Service d'écoute<br/>(Foreground Service)]
    B --> C[⚙️ Moteur de Mapping<br/>(Profils stockés en DB)]
    C -->|En fonction du profil| D[📲 Actions Android]
    D --> D1[⌨️ KeyEvent (Volume, Back...)]
    D --> D2[👆 TouchEvent (Gestes simulés)]
    D --> D3[🚀 Intents (lancer apps, raccourcis...)]

    subgraph UI[🖥️ Interface Utilisateur]
        E1[Créer / éditer profils]
        E2[Sélectionner application cible]
        E3[Activer / désactiver mappings]
    end

    UI --> C
