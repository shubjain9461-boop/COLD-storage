flowchart TD
    A([🌐 User Opens cold-help.html]) --> B[Hero Section\nCOLD-Help Landing Page]

    B --> C{User Action}

    C -->|🔍 Find Your Crop| D[Crop Storage Guide]
    C -->|📚 Learn Cold Storage| E[Awareness Section]
    C -->|Navbar: Seasonal| F[Seasonal Crops]
    C -->|Navbar: Profit Tips| G[Profit Protection]

    %% CROP GUIDE FLOW
    D --> D1[Search Bar\nType crop name]
    D --> D2[Filter Pills\nAll / Veg / Fruit /\nEasy / Handle with Care]
    D1 & D2 --> D3[Filtered Crop Grid\n18 crop tiles shown]
    D3 --> D4{Tap a Crop Tile}
    D4 --> D5[Detail Panel Opens ↓]

    D5 --> D5A[🌡️ Temperature Card\nIdeal °C + Range\nAnimated Thermometer]
    D5 --> D5B[💧 Humidity Card\nIdeal % + Range\nArc Gauge Visual]
    D5 --> D5C[📅 Duration Card\nStorage window\nProgress Bar]
    D5 --> D5D[⚠️ Risk Card\nLow / Medium / High\nEthylene rating]

    D5A & D5B & D5C & D5D --> D6[💡 4 Storage Tips]
    D6 --> D7[⚠️ Special Precaution Block]
    D7 --> D8[✅ Compatible Crops chips]
    D8 -->|Click compatible crop| D4

    %% SEASONAL FLOW
    F --> F1{Select Season Tab}
    F1 -->|☀️ Summer| F2[Summer Crops\ne.g. Mango, Tomato,\nWatermelon, Chilli]
    F1 -->|🌧️ Monsoon| F3[Monsoon Crops\ne.g. Banana, Tomato, Chilli]
    F1 -->|🍂 Post-Monsoon| F4[Post-Monsoon Crops\ne.g. Apple, Potato,\nCarrot, Pomegranate]
    F1 -->|❄️ Winter| F5[Winter Crops\ne.g. Onion, Cabbage,\nCauliflower, Garlic, Pea]
    F2 & F3 & F4 & F5 --> F6[Season Crop Card\nShows Temp · Humidity · Duration]
    F6 -->|Click card| D4

    %% PROFIT
    G --> G1[6 Profit Tip Cards]
    G1 --> G1A[🌡️ Perfect Temperature]
    G1 --> G1B[💧 Humidity Management]
    G1 --> G1C[📦 Packaging ROI]
    G1 --> G1D[🔄 Market Timing]
    G1 --> G1E[🚚 Cold Chain]
    G1 --> G1F[📊 Record Keeping]

    %% AWARENESS
    E --> E1[India Loss Statistics\n40% waste · ₹92000 Cr annual]
    E --> E2[Why Temperature Matters\nWrong 20°C vs Correct 1–4°C visual]
    E --> E3[Ethylene Danger Explained]
    E --> E4[Humidity Weight Loss]
    E --> E5[Chilling Injury Warning]

    %% STYLING
    style A fill:#050d1a,color:#00d4ff,stroke:#00d4ff
    style D5 fill:#0f2040,color:#e2eef5,stroke:#00d4ff
    style D5A fill:#0a1628,color:#00d4ff,stroke:#162850
    style D5B fill:#0a1628,color:#00e5a0,stroke:#162850
    style D5C fill:#0a1628,color:#ffb800,stroke:#162850
    style D5D fill:#0a1628,color:#ff4d6d,stroke:#162850
    style B fill:#0a1628,color:#e2eef5,stroke:#162850
    style C fill:#0f2040,color:#e2eef5,stroke:#00d4ff
```

---

## 📁 README — COLD-Help

### Overview
A single-file React app (`cold-help.html`) — no build tools, no backend, no install. Open in any browser.

### File Structure
```
cold-help.html          ← Entire app (HTML + CSS + React + Data)
