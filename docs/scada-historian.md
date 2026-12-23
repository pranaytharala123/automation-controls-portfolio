# SCADA and historian architecture

```mermaid
flowchart LR
  DELTAV[DeltaV batch] --> KEPS[ Kepware / OPC UA ]
  PLC[Studio 5000 / PlantPAx] --> KEPS
  KEPS --> PI[AVEVA PI historian]
  PLC --> FT[FactoryTalk equipment displays]
  DELTAV --> IGN[Ignition alarm and trend displays]
  PI --> REPORTS[Batch and downtime reports]
```

Design rule: historian tags are selected for batch/downtime decisions, checked for quality and timestamp behavior, and named consistently with the controlling equipment. Alarm displays support operations; historian reports support trend and downtime analysis.
