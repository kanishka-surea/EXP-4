# EXPERIMENT NO. 4 – HALF WAVE AND FULL WAVE BRIDGE RECTIFIERS

| **Name:** |Kanishka S | **Reg. No.:** | 26017655 |
|---|---|---|---|
| **Date:** | 01/12/2026| **Batch / Section:** |26ODJ102 |

---

## AIM

To study the half wave and full wave bridge rectifiers with and without filter and to observe their input and output waveforms using Proteus.

## COMPONENTS AND EQUIPMENT REQUIRED

| S. No. | Components / Equipment |
|:---:|:---|
| 1 | Diodes |
| 2 | Resistor (load) |
| 3 | Capacitors (filter) |
| 4 | Step-down transformer |
| 5 | Voltmeter |
| 6 | Ammeter |
| 7 | Breadboard |
| 8 | CRO |
| 9 | Connecting wires |
| 10 | Simulation software – Proteus Design Suite |

## THEORY

A rectifier changes AC to DC and is an essential part of a power supply. The unique property of a diode, permitting current to flow in only one direction, is utilised in rectifiers.

### Half wave rectifier

Mains supply is applied to the primary of the step-down transformer. All the positive half cycles of the stepped-down AC supply pass through the diode and all the negative half cycles are eliminated. The peak value of the output voltage is less than the peak value of the input voltage by about 0.6 V because of the voltage drop across the diode. For a half wave rectifier, **Vrms = Vm/2** and **Vdc = Vm/π**, where Vrms is the RMS value of the output, Vdc is the average value of the output and Vm is the peak value of the output.

### Full wave bridge rectifier

During the positive half cycle of the secondary voltage, diodes D1 and D3 are forward biased and D2 and D4 are reverse biased, so current flows through the secondary winding, D1, the load resistor and D3. During the negative half cycle, D2 and D4 are forward biased and D1 and D3 are reverse biased, so current flows through the secondary winding, D2, the load resistor and D4. In both half cycles the current through the load resistor is in the same direction. The peak output voltage is less than the peak input voltage by about 1.2 V due to the drop across two diodes. For a full wave bridge rectifier, **Vrms = Vm/√2** and **Vdc = 2Vm/π**.

### Filters

All rectifier outputs contain a considerable amount of ripple in addition to the DC component. To remove the AC components, a filter is connected at the output of the rectifier. Capacitor input, choke input, RC, CRC, LC and CLC filters are commonly used; the capacitor input filter is the simplest and cheapest. A high-value capacitor C is connected in shunt with the load resistor RL. The capacitor charges to the peak voltage when a half cycle appears at the output. After the peak, the capacitor discharges slowly through RL, since the diode is reverse biased by the capacitor voltage. Before the capacitor voltage drops substantially, the next output cycle arrives and the capacitor recharges to the peak.

## PROCEDURE

1. Wire up the half wave rectifier circuit without capacitor after testing all the components.
2. Switch on the mains supply. Observe the transformer secondary voltage waveform and the output voltage waveform across the load resistor simultaneously on the CRO.
3. Connect the capacitor filter across the load and observe the waveforms. Repeat for different capacitor values.
4. Repeat the above steps for the full wave bridge rectifier.
5. Simulate both rectifiers, with and without filter, in Proteus and capture the input and output waveforms on the virtual oscilloscope.

## CIRCUIT DIAGRAMS

### Half wave rectifier without filter


<img width="1080" height="499" alt="WhatsApp Image 2026-11-30 at 23 03 15" src="https://github.com/user-attachments/assets/2426562a-bf47-4856-8e60-d3e5aa360640" />

**Figure 1:** Half wave rectifier without filter

### Half wave rectifier with filter
<img width="1080" height="548" alt="WhatsApp Image 2026-11-30 at 23 04 27" src="https://github.com/user-attachments/assets/d0758b91-52a9-44e3-ad20-0b91b19d42c5" />



**Figure 2:** Half wave rectifier with filter

### Full wave bridge rectifier without filter


<img width="1080" height="417" alt="WhatsApp Image 2026-11-30 at 23 06 20" src="https://github.com/user-attachments/assets/75382b69-e26e-42e8-88a1-34770f3c489a" />

**Figure 3:** Full wave bridge rectifier without filter

### Full wave bridge rectifier with filter


<img width="1080" height="547" alt="WhatsApp Image 2026-11-30 at 23 10 11" src="https://github.com/user-attachments/assets/816e4ce5-fe57-4154-b826-88eb0fc889f7" />

**Figure 4:** Full wave bridge rectifier with filter

## SIMULATION AND WAVEFORMS USING PROTEUS

Build each rectifier in Proteus, with and without the capacitor filter. Use the virtual oscilloscope to display the input (secondary) and output waveforms together, and paste the screenshots below.

### Half wave rectifier without filter – waveform


<img width="1080" height="613" alt="WhatsApp Image 2026-12-01 at 08 55 01" src="https://github.com/user-attachments/assets/0747aed3-f3aa-4a35-bae8-cfcdc19b6e0e" />
<img width="1080" height="604" alt="WhatsApp Image 2026-12-01 at 08 56 09" src="https://github.com/user-attachments/assets/42b41eeb-dacb-4789-9e2a-97aa8ceea255" />

**Figure 5:** Proteus waveform – half wave rectifier without filter

### Half wave rectifier with filter – waveform
<img width="1080" height="778" alt="WhatsApp Image 2026-12-01 at 08 57 32" src="https://github.com/user-attachments/assets/50d66cf2-0a19-4fe6-8caf-91c0beffdbf7" />

<img width="1080" height="582" alt="WhatsApp Image 2026-12-01 at 08 58 40" src="https://github.com/user-attachments/assets/8b731c82-4b80-42f9-b167-93d82bc4a367" />



**Figure 6:** Proteus waveform – half wave rectifier with filter

### Full wave bridge rectifier without filter – waveform
<img width="1080" height="478" alt="WhatsApp Image 2026-12-01 at 08 59 40" src="https://github.com/user-attachments/assets/f422b568-1843-4fac-af46-2925852a0958" />
<img width="1080" height="676" alt="WhatsApp Image 2026-12-01 at 09 00 28" src="https://github.com/user-attachments/assets/d6a6d5fb-d382-48c2-9d63-73f79f83f5a4" />



**Figure 7:** Proteus waveform – full wave bridge rectifier without filter

### Full wave bridge rectifier with filter – waveform


<img width="1080" height="347" alt="WhatsApp Image 2026-12-01 at 09 01 28" src="https://github.com/user-attachments/assets/664081bc-dd33-422b-a3be-ec76848f5349" />
<img width="1080" height="573" alt="WhatsApp Image 2026-12-01 at 09 03 50" src="https://github.com/user-attachments/assets/6e8324b4-36f2-401c-bbb5-10b064c1d18a" />

**Figure 8:** Proteus waveform – full wave bridge rectifier with filter

## FORMULAE

### A. Half wave rectifier

- Average (DC) voltage: **Vdc = Vm / π**
- Average (DC) current: **Idc = Im / π**
- RMS voltage: **Vrms = Vm / 2**
- RMS current: **Irms = Im / 2**
- Ripple factor: **γ = √[(Vrms / Vdc)² − 1] = 1.21**
- Rectification efficiency: **η = Pdc / Pac × 100 = (Idc² RL) / (Irms² RL) × 100 = 40.6 %**
- Form factor: **FF = Vrms / Vdc = 1.57**
- Peak factor: **PF = Vm / Vrms = 2**
- Peak inverse voltage: **PIV = Vm**

### B. Full wave bridge rectifier

- Average (DC) voltage: **Vdc = 2Vm / π**
- Average (DC) current: **Idc = 2Im / π**
- RMS voltage: **Vrms = Vm / √2**
- RMS current: **Irms = Im / √2**
- Ripple factor: **γ = √[(Vrms / Vdc)² − 1] = 0.482**
- Rectification efficiency: **η = Pdc / Pac × 100 = (Idc² RL) / (Irms² RL) × 100 = 81.2 %**
- Form factor: **FF = Vrms / Vdc = 1.11**
- Peak factor: **PF = Vm / Vrms = √2 = 1.414**
- Peak inverse voltage: **PIV = Vm**

### C. With capacitor filter

- Half wave: **γ = 1 / (2√3 f C RL)**
- Full wave bridge: **γ = 1 / (4√3 f C RL)**

### D. Regulation

- **% Regulation = (VNL − VFL) / VFL × 100**

Vm – peak output voltage; Im – peak load current (Im = Vm / RL); RL – load resistance; f – supply frequency (50 Hz); C – filter capacitance; VNL – no-load voltage; VFL – full-load voltage.

## RESULT

Thus, the input and output waveforms of the half wave and full wave bridge rectifiers with and without filter were observed using Proteus.
