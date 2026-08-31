# 🌱 Welcome to the Brad Technology Open Source Community

> **Sovereign Agronomy, High-Precision Microclimate Computing & LoRaWAN IoT Telemetry Framework**  
> 🌐 **Official Portal & Interactive Simulator:** [**https://brad.community**](https://brad.community)  
> 📦 **Monorepo Codebase:** [**`bradtech-oss/stack`**](https://github.com/bradtech-oss/stack)  
> ⚖️ **License:** GNU Affero General Public License v3.0 (AGPL-v3) • Copyright (C) 2026 Olivier Lépine

---

## 🌟 Featured Open-Source TypeScript Packages

All packages are written in **pure TypeScript / Bun**, strictly typed with zero dynamic heap allocations in hot paths, and tested with 100% test coverage.

| Package | Purpose & Agronomic Formulae | Source Code |
| :--- | :--- | :--- |
| **[`@bradtech/sensor-lorawan`](https://github.com/bradtech-oss/stack/tree/main/packages/sensor-lorawan)** | ChirpStack LoRaWAN binary decoder (Float32 Little-Endian) & FPort pipeline | [Source](https://github.com/bradtech-oss/stack/tree/main/packages/sensor-lorawan) • [HOWTO](https://github.com/bradtech-oss/stack/blob/main/packages/sensor-lorawan/HOWTO.md) |
| **[`@bradtech/sensor`](https://github.com/bradtech-oss/stack/tree/main/packages/sensor)** | Sensor micro-framework, `BaseSensorConverter`, `ConverterRegistry` & `ReplayEngine` | [Source](https://github.com/bradtech-oss/stack/tree/main/packages/sensor) • [HOWTO](https://github.com/bradtech-oss/stack/blob/main/packages/sensor/HOWTO.md) |
| **[`@bradtech/sensor-soil`](https://github.com/bradtech-oss/stack/tree/main/packages/sensor-soil)** | Capacitive VWC %, plot linear regression ($y = ax + b$), van Genuchten $pF$, normalized EC @ 25°C | [Source](https://github.com/bradtech-oss/stack/tree/main/packages/sensor-soil) • [HOWTO](https://github.com/bradtech-oss/stack/blob/main/packages/sensor-soil/HOWTO.md) |
| **[`@bradtech/sensor-air`](https://github.com/bradtech-oss/stack/tree/main/packages/sensor-air)** | Canopy microclimate, foliar Vapor Pressure Deficit (VPD in kPa), FAO-56 $ET_0$ & Frost Risk | [Source](https://github.com/bradtech-oss/stack/tree/main/packages/sensor-air) • [HOWTO](https://github.com/bradtech-oss/stack/blob/main/packages/sensor-air/HOWTO.md) |
| **[`@bradtech/sensor-weather`](https://github.com/bradtech-oss/stack/tree/main/packages/sensor-weather)** | Rain gauge accumulation & intensity (mm/h), 16-cardinal wind, solar PAR PPFD & barometric QNH | [Source](https://github.com/bradtech-oss/stack/tree/main/packages/sensor-weather) • [HOWTO](https://github.com/bradtech-oss/stack/blob/main/packages/sensor-weather/HOWTO.md) |
| **[`@bradtech/sensor-power`](https://github.com/bradtech-oss/stack/tree/main/packages/sensor-power)** | Li-Ion battery SoC % non-linear polynomial, brownout protection & MPPT solar harvesting | [Source](https://github.com/bradtech-oss/stack/tree/main/packages/sensor-power) • [HOWTO](https://github.com/bradtech-oss/stack/blob/main/packages/sensor-power/HOWTO.md) |
| **[`@bradtech/sensor-acoustic`](https://github.com/bradtech-oss/stack/tree/main/packages/sensor-acoustic)** | Digital I2S dBA SPL sound pressure level & acoustic rain/wind spectrum detection | [Source](https://github.com/bradtech-oss/stack/tree/main/packages/sensor-acoustic) • [HOWTO](https://github.com/bradtech-oss/stack/blob/main/packages/sensor-acoustic/HOWTO.md) |
| **[`@bradtech/ontologies`](https://github.com/bradtech-oss/stack/tree/main/packages/ontologies)** | Open Knowledge Format (OKF v0.1) agricultural taxonomies (soils, crops, irrigations) & JSON-LD | [Source](https://github.com/bradtech-oss/stack/tree/main/packages/ontologies) • [HOWTO](https://github.com/bradtech-oss/stack/blob/main/packages/ontologies/HOWTO.md) |
| **[`@bradtech/types`](https://github.com/bradtech-oss/stack/tree/main/packages/types)** | Strongly-typed template literal URIs (`probes/X`, `plots/Y`, `okf:metric/Z`), QUDT units | [Source](https://github.com/bradtech-oss/stack/tree/main/packages/types) • [README](https://github.com/bradtech-oss/stack/blob/main/packages/types/README.md) |

---

## 📐 Architecture Pipeline

```mermaid
flowchart LR
    subgraph Edge ["1. Physical Probes & Edge"]
        Probes["📡 Physical Probes<br>(BradOS Firmware)"]
    end

    subgraph Network ["2. Sovereign Network Server"]
        ChirpStack["🌐 ChirpStack LoRaWAN<br>Basicstation WSS"]
    end

    subgraph Converters ["3. @bradtech Converters"]
        Pipeline["⚙️ @bradtech/sensor-lorawan<br>LoRaWanPipeline"]
        AirConv["💨 @bradtech/sensor-air<br>(VPD, ET₀, Frost)"]
        SoilConv["🌱 @bradtech/sensor-soil<br>(VWC %, pF, EC)"]
    end

    subgraph Ledger ["4. Immutable Ledger"]
        DataPoints["📊 Immutable DataPoints<br>(OKF Format • PostgreSQL)"]
    end

    Probes -->|Float32 LE Trame| ChirpStack
    ChirpStack -->|JSON Uplink MQTT| Pipeline
    Pipeline --> AirConv
    Pipeline --> SoilConv
    AirConv --> DataPoints
    SoilConv --> DataPoints
```

---

## 🚀 Quickstart Example

```typescript
import { LoRaWanPipeline } from '@bradtech/sensor-lorawan'

// Raw uplink frame received from ChirpStack MQTT
const dataPoints = LoRaWanPipeline.process({
  deviceInfo: {
    deviceName: 'b25s004',
    devEui: '8c1f640000000004',
    tags: { plot: 'plots/saint-emilion-01' }
  },
  fPort: 15,
  data: 'AAAAQEF', // 24.0°C in Float32 Little-Endian
  publishedAt: new Date().toISOString()
})

console.log(dataPoints)
// [
//   { kind: 'measured', metric: 'okf:crop/canopy/temperature', value: 24.0, unit: '°C' },
//   { kind: 'computed', metric: 'okf:crop/canopy/vpd', value: 1.05, unit: 'kPa', algorithmCode: 'FAO-56_TETENS_VPD' }
// ]
```

---

## 🌐 Community Links & Resources

- 🌍 **Portal & Interactive Simulator:** [https://brad.community](https://brad.community)
- 📚 **Architecture Specifications:** [`docs/architecture/index.md`](https://github.com/bradtech-oss/stack/blob/main/docs/architecture/index.md)
- ⚖️ **License:** [GNU Affero General Public License v3.0 (AGPL-v3)](https://github.com/bradtech-oss/stack/blob/main/LICENSE.md)

---

<details>
<summary>🇫🇷 <b>Version Française (Cliquez pour dérouler)</b></summary>

### Bienvenue dans la Communauté Open-Source Brad Technology

> **Cadre d'Agronomie Souveraine, Calcul Microclimatique de Haute Précision & Télémétrie IoT LoRaWAN**  
> 🌐 **Portail Officiel & Simulateur Interactif :** [**https://brad.community**](https://brad.community)  
> 📦 **Monorepo du Code Source :** [**`bradtech-oss/stack`**](https://github.com/bradtech-oss/stack)  
> ⚖️ **Licence :** GNU Affero General Public License v3.0 (AGPL-v3) • Copyright (C) 2026 Olivier Lépine

Tous les paquets sont écrits en **TypeScript / Bun pur**, fortement typés, sans allocation dynamique sur les chemins critiques et avec 100 % de couverture de tests.

Consultez le portail en ligne sur [**https://brad.community**](https://brad.community) pour explorer le simulateur de décodage en temps réel et tester vos trames de capteurs.

</details>
