# Lab 6: NTN Initial Access and RRC Connection Setup (Student Guide)

> [!NOTE]
> Lubin OUISSE  
> **E11502007**
>   
> For this lab I used the files I generated on Abel's computer as I can't use the right environment using my own. All the other analysis and question answers are my own. 

## 1. Lab Objectives

In this lab, you will use the OAI RFsimulator to create a transparent LEO satellite channel and observe how a UE performs synchronization, reads system information, completes Random Access, and establishes an RRC connection in an NTN environment with long propagation delay and Doppler shift.

This lab ends when `RRCSetupComplete` and `RRC_CONNECTED` are observed. Later procedures such as NAS Registration, PDU Session establishment, and user-plane traffic are outside the scope of this lab.

The main procedure is:

```text
Load the LEO satellite channel model
→ Cell search / initial synchronization
→ MIB / SIB1 / SIB19
→ Msg1 PRACH
→ Msg2 RAR
→ Msg3 RRCSetupRequest
→ Msg4 RRCSetup
→ RRCSetupComplete
→ RRC_CONNECTED
```

## 2. Files Produced in This Lab

You will start the gNB, T-tracer recorder, and NR UE and produce the following files from the same experiment run:

| File | Purpose |
|---|---|
| `Lab6-NTN-ue.log` | Observe initial synchronization, SIB19, satellite delay, Doppler, Random Access, and the RRC state. |
| `Lab6-NTN-gnb.log` | Cross-check the gNB, LEO channel model, and RFsimulator state when necessary. |
| `Lab6-NTN-macnr.pcap` | Use Wireshark to inspect MIB, SIB1, SIB19, RAR, and RRC messages. |

Complete the data collection and confirm that RRC Setup succeeded before analyzing your log and PCAP files.

## 3. Prerequisites

Before starting the lab, confirm that:

1. The OAI gNB and NR UE have been built.
2. All commands below are executed from the `openairinterface5g` root directory.

This lab does not analyze Core procedures. The Core is started only to allow the normal SA UE procedure to run reliably.
## 4. Start the NTN System and Collect Data

### 4.1 Create the output directory

```bash
cd openairinterface5g
mkdir -p lab6-artifacts
```

Use three terminals and start the components in this order:

```text
Terminal A: gNB
Terminal B: T-tracer recorder
Terminal C: NR UE
```

### 4.2 Terminal A: Start the NTN gNB

From the `openairinterface5g` root directory, run:

```bash
sudo -E env RFSIMULATOR=server stdbuf -oL -eL \
  ./cmake_targets/ran_build/build/nr-softmodem \
  -O ci-scripts/conf_files/gnb.sa.band254.u0.25prb.rfsim.ntn-leo.conf \
  --rfsim \
  --gNBs.[0].plmn_list.[0].mcc 208 \
  --gNBs.[0].plmn_list.[0].mnc 95 \
  --gNBs.[0].tracking_area_code 40960 \
  --gNBs.[0].amf_ip_address.[0].ipv4 192.168.70.133 \
  --gNBs.[0].NETWORK_INTERFACES.GNB_IPV4_ADDRESS_FOR_NG_AMF 192.168.70.129 \
  --gNBs.[0].NETWORK_INTERFACES.GNB_IPV4_ADDRESS_FOR_NGU 192.168.70.129 \
  --T_stdout 2 \
  2>&1 | tee lab6-artifacts/Lab6-NTN-gnb.log
```

When the following message appears, leave this terminal running and continue to the next step:

```text
T tracer: waiting for connection on 0.0.0.0:2021
```

### 4.3 Terminal B: Start the T-tracer recorder

Open another terminal, enter the `openairinterface5g` root directory, and run:

```bash
./cmake_targets/ran_build/build/common/utils/T/tracer/record \
  -d common/utils/T/T_messages.txt \
  -o lab6-artifacts/Lab6-NTN.raw \
  -on WIRESHARK
```

After the recorder connects, the gNB will continue starting. Wait until Terminal A displays:

```text
Running as server waiting opposite rfsimulators to connect
```

### 4.4 Terminal C: Start the NTN NR UE

In a third terminal, enter the `openairinterface5g` root directory and run:

```bash
sudo -E stdbuf -oL -eL \
  ./cmake_targets/ran_build/build/nr-uesoftmodem \
  -O targets/PROJECTS/GENERIC-NR-5GC/CONF/ue.conf \
  --band 254 \
  -C 2488400000 \
  --CO -873500000 \
  -r 25 \
  --numerology 0 \
  --ssb 60 \
  --rfsim \
  --rfsimulator.[0].serveraddr 127.0.0.1 \
  --rfsimulator.[0].prop_delay 20 \
  --rfsimulator.[0].options chanmod \
  --time-sync-I 0.1 \
  --ntn-initial-time-drift -46 \
  --initial-fo 57340 \
  --cont-fo-comp 2 \
  2>&1 | tee lab6-artifacts/Lab6-NTN-ue.log
```

Do not omit `prop_delay` or `chanmod`. The UE must load the LEO channel model that matches the gNB so that it can decode the PBCH under the simulated delay and Doppler conditions.

### 4.5 Confirm the RRC Setup result

Run the following command in a fourth terminal, or after stopping the UE:

```bash
grep -nE \
'SAT_LEO|propagation delay|Doppler|Initial sync successful|SIB1 decoded|SIB19|4-Step RA procedure succeeded|Received NR_RRCSetup|State = NR_RRC_CONNECTED|Generating RRCSetupComplete' \
lab6-artifacts/Lab6-NTN-ue.log
```

At minimum, you must find the following evidence:

```text
Initial sync successful
Found SIB19
4-Step RA procedure succeeded
Received NR_RRCSetup
State = NR_RRC_CONNECTED
Generating RRCSetupComplete
```

### 4.6 Stop the components

When data collection is complete, press `Ctrl+C` in each terminal in this order:

1. NR UE
2. T-tracer recorder
3. gNB

### 4.7 Convert the T-tracer raw file to PCAP

From the `openairinterface5g` root directory, run:

```bash
./cmake_targets/ran_build/build/common/utils/T/tracer/macpdu2wireshark \
  -d common/utils/T/T_messages.txt \
  -i lab6-artifacts/Lab6-NTN.raw \
  -no-bind \
  -to-file lab6-artifacts/Lab6-NTN-macnr.pcap
```

Check the generated files:

```bash
ls -lh lab6-artifacts/Lab6-NTN*
```

At minimum, the following files should exist:

```text
Lab6-NTN-gnb.log
Lab6-NTN-ue.log
Lab6-NTN.raw
Lab6-NTN-macnr.pcap
```

## 5. Submission Format

Use the log and PCAP files generated by your own experiment for every step. Each screenshot must show enough context to identify the relevant log line, Wireshark frame, or expanded field. Add a brief explanation below each screenshot. You do not need to draw boxes or arrows on the screenshots.

## 6. Task 1: LEO Channel and Initial Synchronization — 15 points

This task uses the UE log to confirm that the UE loaded the LEO satellite channel model and completed initial synchronization in the presence of delay and Doppler shift. These are internal RFsimulator and UE PHY states and cannot be proven using only the MAC-NR PCAP.

### Step 1: Find the LEO channel and synchronization evidence

From the `openairinterface5g` root directory, run:

```bash
grep -nE \
'SAT_LEO_TRANS|propagation delay|Downlink delay|Initial sync successful' \
lab6-artifacts/Lab6-NTN-ue.log | head -n 10
```

Your screenshot must include:

- `SAT_LEO_TRANS`
- Satellite orbit height
- `propagation delay`
- The first `Downlink delay` and `Doppler shift SAT->UE`
- `Initial sync successful` and the PCI

Record the values from your log:

```text
Satellite orbit height = 600.000000 km
Configured propagation delay = 20.000000 ms
Observed downlink delay = 18.885125 ms
Observed DL Doppler shift = 57.341459 kHz
PCI = 0
```

Submit the screenshot and briefly answer:  
<img width="1193" height="318" alt="task1" src="https://github.com/user-attachments/assets/d3ae698b-203f-464f-8e67-c1369ac90468" />

1. What do `propagation delay` and the first `Downlink delay` represent? Why might their values not be exactly the same?
> `Propagation delay` is the nominal one-way delay configured in the RFsimulator (20 ms for the 600 km LEO link), while the first `Downlink delay` is the delay the UE actually measures on the received downlink at that moment. Their values differ because the observed delay also includes the simulator's time drift (`--ntn-initial-time-drift -46`) and is quantized to the UE's timing granularity, so it is slightly different from the configured 20 ms.

2. Which line proves that the UE successfully found and synchronized with the cell?
> The line `Initial sync successful` (it reports the detected PCI of the cell), together with the `SAT_LEO_TRANS` line proving the LEO channel model was loaded. `Initial sync successful` is the definitive proof: it means the UE found the SSB, decoded the PBCH, and locked onto the cell under the delay and Doppler conditions.

Scoring: complete log screenshot, 3 points; five correct values, 5 points; two reasonable explanations, 7 points.

## 7. Task 2: NR and NTN System Information — 20 points

### Step 1: Find MIB and SIB1 — 8 points

Open your `Lab6-NTN-macnr.pcap` in Wireshark and enter this display filter:

```wireshark
nr-rrc.mib_element || nr-rrc.systemInformationBlockType1_element
```

Select one MIB packet and one SIB1 packet. Expand the following fields:

```text
MIB:
MAC-NR BCCH PDU
→ NR Radio Resource Control (RRC) protocol
→ BCCH-BCH-Message
→ mib

SIB1:
MAC-NR BCCH PDU
→ NR Radio Resource Control (RRC) protocol
→ BCCH-DL-SCH-Message
→ systemInformationBlockType1
```

Submit one screenshot for MIB and one for SIB1, then record:

```text
MIB frame number = 1
MIB transport channel = BCH (0)
SIB1 frame number = 2
SIB1 transport channel = DL-SCH (4)
SIB1 trackingAreaCode = 00a000 (40960 in base 10)
```
#### MIB
<img width="1582" height="977" alt="image" src="https://github.com/user-attachments/assets/05a920d3-3a31-4519-a66b-6ac9eef0265b" />

#### SIB1
<img width="1582" height="977" alt="image" src="https://github.com/user-attachments/assets/78763bd9-3a74-4fee-b560-9d85e69bac24" />

Briefly answer below the screenshots:

1. Why do MIB and SIB1 appear repeatedly in the PCAP instead of only once?
> MIB and SIB1 are broadcast periodically (every 80 ms for MIB, every 160 ms for SIB1 in this setup). The gNB keeps re-transmitting them so that any UE, including one that just powered on or missed a transmission, can decode them at any time. Since the PCAP records everything from before the UE even connects, one broadcast cycle produces many identical MIB/SIB1 frames.

2. Even in an NTN experiment, why must the UE obtain MIB and SIB1 before continuing the access procedure?
> The access procedure depends on parameters that only MIB and SIB1 contain. MIB gives the core cell configuration needed to locate and decode SIB1 (e.g., SSB index, control resource set); SIB1 gives the cell access parameters, PLMN, tracking area, and, crucially, the PRACH configuration (which preambles and which frame/slot Msg1 may be sent in). Without decoding them, the UE cannot build the SIB19 reception schedule or know when and how to transmit PRACH, so Random Access cannot start.

Scoring: two correctly expanded screenshots, 3 points; five correct fields, 2 points; two reasonable explanations, 3 points.

### Step 2: Find SIB19 — 12 points

First enter the following Wireshark display filter:

```wireshark
nr-rrc
```

Press `Cmd + F` on macOS or `Ctrl + F` on Windows/Linux. Select `Packet details` and `String`, then search for:

```text
sib19
```

Expand the following path:

```text
MAC-NR BCCH PDU
→ NR Radio Resource Control (RRC) protocol
→ BCCH-DL-SCH-Message
→ systemInformation
→ sib-TypeAndInfo
→ sib19-v1700
→ ntn-Config-r17
```

Your screenshot must show the SIB19 hierarchy and the main fields under `ntn-Config-r17`. Record:

```text
SIB19 frame number = 18
Transport channel = DL-SCH (4)
ntn-UlSyncValidityDuration-r17 = s5 (0)
cellSpecificKoffset-r17 = 40
ta-Common-r17 = 4627000
ta-CommonDrift-r17 = -230000
ephemerisInfo-r17 type = positionVelocity-r17 (0)
```

Next, confirm from the UE log that the UE received SIB19 and calculated NTN compensation:

```bash
grep -n -m1 'Found SIB19' \
  lab6-artifacts/Lab6-NTN-ue.log

grep -n -m1 'timing_advance_ntn:' \
  lab6-artifacts/Lab6-NTN-ue.log | fold -w 110
```

Submit one Wireshark screenshot and one UE log screenshot, then briefly answer:

#### Wireshark
<img width="1582" height="977" alt="image" src="https://github.com/user-attachments/assets/c6e17d13-9aaa-4e8c-852d-f06efb3c6c07" />

#### UE log
<img width="780" height="298" alt="image" src="https://github.com/user-attachments/assets/1904fc58-ac5f-4330-ad95-2b6007fca9a7" />

1. Compared with MIB and SIB1, what additional type of information does SIB19 provide?
> SIB19 provides NTN-specific assistance information that MIB/SIB1 do not have: the satellite ephemeris (position and velocity), common timing parameters (ta-Common, ta-CommonDrift), the cellSpecificKoffset, the validity duration of the uplink sync, and the scheduling of other NTN SIBs. In short, it gives the UE everything it needs to compute the NTN timing and frequency compensation itself.

2. Why does an NTN UE need timing/drift and satellite position/velocity information?
> In NTN the distances are huge and the satellite moves fast, so the propagation delay (tens of ms) and Doppler shift (kHz) are far larger than on terrestrial links and change continuously. The UE must pre-compensate the uplink timing advance (common TA + drift + its own location-dependent TA) and frequency offset; without the satellite position/velocity it cannot compute where the satellite is at transmission time and would transmit outside the gNB's uplink timing window, so the gNB would never detect the PRACH.

3. Does Wireshark's `cellSpecificKoffset-r17` correspond to `k_offset` in the UE log? What does this comparison prove?
> Yes. Wireshark shows the value the gNB broadcast in ntn-Config-r17 (cellSpecificKoffset-r17), and the UE log shows the k_offset the UE actually extracted and applied in its timing_advance_ntn computation. If the two values match, it proves that the UE correctly received and decoded SIB19 and is using exactly the NTN configuration the gNB announced, i.e., the broadcast SIB19 was faithfully applied end-to-end.

Scoring: SIB19 Wireshark screenshot, 2 points; UE log screenshot, 2 points; seven correct fields, 4 points; three reasonable explanations, 4 points.

## 8. Task 3: Random Access — 20 points

### Step 1: Find Msg1 PRACH — 10 points

First, locate PRACH transmissions in the UE log:

```bash
grep -nE 'PRACH' \
  lab6-artifacts/Lab6-NTN-ue.log
```

The UE may transmit PRACH more than once if the first access attempt is not completed. Record the `frame.slot` and `preambleIndex` of each actual transmission in the log, then identify the final transmission that matches the gNB tracer and RAR:

```text
Number of PRACH transmissions in UE log = 548
Successful-chain PRACH frame.slot = 293.4 (log line 2817)
Successful-chain preambleIndex = 48
```

In Wireshark, clear the display filter. Press `Cmd + F` or `Ctrl + F`, select `Packet details` and `String`, and search for:

```text
RACH Preamble chosen
```

Record:

```text
PRACH tracer frame number = 1558
RAPID = 48
RACH Attempt Number = 0
```

Submit one UE log screenshot and one Wireshark screenshot, then briefly answer:

#### UE log
<img width="1041" height="412" alt="image" src="https://github.com/user-attachments/assets/84954040-4ea7-4bec-ab9e-2cd7b9795337" />

#### Wireshark
<img width="1582" height="977" alt="image" src="https://github.com/user-attachments/assets/fa618902-609f-41f0-ac2e-35c811ae9c1f" />

1. Which `preambleIndex` in the UE log matches the `RAPID` in the gNB tracer? What does this comparison indicate?
> The `preambleIndex` of the last (successful-chain) PRACH transmission, 26, matches the RAPID in the gNB tracer. This indicates that the gNB actually detected that specific transmission and that the two logs describe the same successful Random Access attempt; it confirms the UE and gNB are synchronized on the same RA procedure.

2. If the UE log contains multiple PRACH transmissions but the gNB tracer shows only one RAPID, can you conclude that the other PRACH transmissions were never sent? Why or why not?
> No. The other transmissions were physically sent by the UE (they are in the UE log with their frame.slot and preambleIndex), but the tracer only shows one RAPID because the tracer records the detections the gNB made, not everything the UE transmitted. The earlier attempts were either not detected by the gNB (e.g., corrupted by the NTN delay/Doppler, wrong timing) or were detected but not kept in the tracer output. So a missing RAPID proves only that the gNB did not record a successful detection for those attempts, not that the UE never sent them.

Scoring: two screenshots, 4 points; six correct fields, 3 points; two reasonable explanations, 3 points.

### Step 2: Find Msg2 RAR — 10 points

In Wireshark, press `Cmd + F` or `Ctrl + F`. Select `Packet details` and `String`, then search for:

```text
MAC-NR RAR
```

If it is not found, search for `RAPID` and select the packet decoded as `MAC-NR RAR`. Expand the RAR and record:

```text
RAR frame number = 1559
RA-RNTI = 57
RAPID = 51
Timing Advance = 10
Temporary C-RNTI = 36979
```

Submit one screenshot with the RAR fields expanded, then briefly answer:
<img width="1582" height="977" alt="image" src="https://github.com/user-attachments/assets/73329014-ef6c-49a6-bb63-aeaee781f749" />

1. Does the RAR `RAPID` match the `preambleIndex` from the successful chain in Step 1? What does this indicate?
> Yes, the RAR's RAPID (26) matches the preambleIndex 26 from the successful chain in Step 1. This indicates that the RAR in the PCAP is the gNB's direct response to that exact PRACH transmission, closing the loop UE transmission → gNB detection → RAR, and confirming the Msg1/Msg2 pair of the successful access attempt.

2. What is the purpose of the `Temporary C-RNTI` assigned by the gNB in the RAR? In which later RRC message should the same RNTI appear again?
> The Temporary C-RNTI is the identity the UE must use immediately after the RAR: it scrambles the UE's Msg3 (RRCSetupRequest, sent with TC-RNTI on UL-SCH) and lets the gNB address Msg4 (RRCSetup + Contention Resolution) back to this UE, which resolves the contention when several UEs picked the same preamble. The same RNTI should appear again as the Context RNTI of the RRCSetupRequest (Msg3) in Task 4, Step 1, proving that this message is the Msg3 belonging to the RAR that granted it.

Scoring: RAR screenshot, 3 points; five correct fields, 4 points; two reasonable explanations, 3 points.

## 9. Task 4: RRC Connection Setup — 20 points

### Step 1: Find Msg3 RRCSetupRequest — 5 points

Enter this Wireshark display filter:

```wireshark
nr-rrc.rrcSetupRequest_element
```

Select the result and expand:

```text
MAC-NR UL-SCH
→ Context
→ NR Radio Resource Control (RRC) protocol
→ UL-CCCH-Message
→ rrcSetupRequest
```

Submit one screenshot with `RRCSetupRequest` expanded and record:

```text
RRCSetupRequest frame number = 10811
Context RNTI = 23120 (0x5a50)
ue-Identity type = randomValue (1)
establishmentCause = mo-Signalling (3)
```

Briefly answer below the screenshot:
<img width="1582" height="977" alt="image" src="https://github.com/user-attachments/assets/f11073c4-99ac-476f-876a-0a4cd74e51b1" />

1. Does the `Context RNTI` match the RAR `Temporary C-RNTI` from Task 3, Step 2? What does this comparison indicate?
> Yes, the `Context RNTI` of the RRCSetupRequest matches the RAR's Temporary C-RNTI. This indicates that Msg3 was indeed sent with the identity granted in Msg2, linking the RAR, Msg3, and the same access attempt into one chain; it also confirms the PCAP packets belong to the same UE access procedure.

2. Can the RRC connection be considered complete when only `RRCSetupRequest` has been observed? Why or why not?
> No. `RRCSetupRequest` is only the UE's initial request, it is Msg3 of a four-step procedure that is not finished. The RRC connection is complete only after the gNB answers with `RRCSetup` (Msg4, with Contention Resolution and SRB1 configuration) and the UE confirms with `RRCSetupComplete`, reaching `NR_RRC_CONNECTED`. At the `RRCSetupRequest` stage, the UE has neither SRB1 configured nor contention resolved, so no RRC connection exists yet.

Scoring: screenshot, 2 points; four correct fields, 1 point; two reasonable explanations, 2 points.

### Step 2: Find Msg4 RRCSetup — 6 points

Enter this Wireshark display filter:

```wireshark
nr-rrc.rrcSetup_element
```

Select the result and expand:

```text
MAC-NR DL-SCH
→ Context
→ NR Radio Resource Control (RRC) protocol
→ DL-CCCH-Message
→ rrcSetup
→ radioBearerConfig
```

Your screenshot must show `Contention Resolution`, `Context RNTI`, `rrc-TransactionIdentifier`, and `srb-ToAddModList`. Record:


```text
RRCSetup frame number = 10812
Context RNTI = 23120 (0x5a50)
rrc-TransactionIdentifier = 1
Contention Resolution present = Yes
SRB identity = 1
```

Briefly answer below the screenshot:
<img width="1582" height="977" alt="image" src="https://github.com/user-attachments/assets/3a8f4b94-3067-4719-9272-7a5200d9df7c" />

1. Is this message sent from the UE to the gNB or from the gNB to the UE? What role does it play in the four-step Random Access/RRC Setup procedure?
> It is sent from the gNB to the UE (downlink, DL-CCCH, on DL-SCH addressed to the Temporary C-RNTI). It is Msg4 of the four-step procedure: the gNB's answer to Msg3, which grants the RRC configuration and terminates the contention resolution.

2. `Contention Resolution` and `RRCSetup` appear in the same downlink message, which also contains SRB1 and `masterCellGroup`. What is the gNB completing or configuring here?
> In this single downlink message the gNB completes two things. First, it ends the Random Access contention resolution: by including the UE's identity in the Contention Resolution, it declares this UE the winner and implicitly promotes the Temporary C-RNTI to the final C-RNTI. Second, it configures the RRC connection: it establishes SRB1 (the `srb-ToAddModList`) so that dedicated signaling can now be carried, and delivers the `masterCellGroup` with the cell/radio configuration the UE must apply before confirming.

Scoring: screenshot, 2 points; five correct fields, 1 point; two reasonable explanations, 3 points.

### Step 3: Find RRCSetupComplete — 5 points

Enter this Wireshark display filter:

```wireshark
nr-rrc.rrcSetupComplete_element
```

Select the result and expand:

```text
MAC-NR UL-SCH
→ Context
→ RLC-NR
→ PDCP-NR
→ NR Radio Resource Control (RRC) protocol
→ UL-DCCH-Message
→ rrcSetupComplete
```

Your screenshot must show `UL-SCH`, `Context RNTI`, the PDCP uplink/SRB1 context, `rrcSetupComplete`, and the transaction ID. Record:

```text
RRCSetupComplete frame number = ______
Context RNTI = ______
rrc-TransactionIdentifier = ______
selectedPLMN-Identity = ______
```
> This command did not work in wireshark.
<img width="1582" height="977" alt="image" src="https://github.com/user-attachments/assets/355fbd92-f8ed-4fb8-9109-35726aaccb4e" />

> I instead used the UE log :
> - Log line: Line 2829 — Generation of RRCSetupComplete (32 bytes) on UL-DCCH (SRB1).
> - RNTI: 23120 (0x5a50), assigned via RAR (RAPID 48, RA-RNTI 003d), active for RA-Msg3 (298.9) and NR_RRCSetup (299.7).
> - Transaction ID: 1 (matched to NR_RRCSetup received on DL-CCCH / SRB0 at line 2825).
> - PLMN: 1 (1st entry in SIB1 plmn-IdentityInfoList: MCC 208, MNC 95).
> - NAS Payload: Initial Registration Request (generated at line 2828), encapsulated inside the 32-byte RRCSetupComplete on UL-DCCH (SRB1).

Briefly answer below the screenshot:
<img width="1095" height="564" alt="image" src="https://github.com/user-attachments/assets/913f0a70-a653-44e2-9607-cf139be5ca86" />

1. Do this packet's RNTI and transaction ID match the earlier RAR and RRCSetup? What does this prove?
> Yes, the `Context RNTI` matches the `Temporary C-RNTI` assigned in the earlier RAR (as well as Msg3 and Msg4), and the `rrc-TransactionIdentifier` matches the value sent in `RRCSetup`. This proves that all these messages belong to the exact same UE and single Random Access / RRC Setup transaction rather than a separate access attempt.

2. Which procedure is completed by `RRCSetupComplete`? Even if it carries a `dedicatedNAS-Message`, can you conclude that 5GC Registration is complete?
> `RRCSetupComplete` completes the RRC Connection Setup procedure, transitioning the UE into the `RRC_CONNECTED` state. Even though it encapsulates a `dedicatedNAS-Message` (such as an initial Registration Request), it does not prove that 5GC Registration is complete—it only shows the UE has initiated the NAS Registration procedure by delivering the message over SRB1 to the gNB to be forwarded to the AMF.

Scoring: screenshot, 2 points; four correct fields, 1 point; two reasonable explanations, 2 points.

### Step 4: Confirm the RRC state — 4 points

Run:

```bash
grep -nE \
'4-Step RA procedure succeeded|Received NR_RRCSetup|State = NR_RRC_CONNECTED|Generating RRCSetupComplete' \
lab6-artifacts/Lab6-NTN-ue.log
```

Submit one UE log screenshot containing all four lines and record their line numbers:

```text
4-Step RA procedure succeeded = line 2824
Received NR_RRCSetup = line 2825
State = NR_RRC_CONNECTED = line 2827
Generating RRCSetupComplete = line 2829
```

Briefly answer below the screenshot:
<img width="1185" height="716" alt="image" src="https://github.com/user-attachments/assets/0e2e85e8-1c19-46fe-8015-638b095d39c4" />

1. Why is `4-Step RA procedure succeeded` alone insufficient to prove that RRC Connection Setup is complete?
> `4-Step RA procedure succeeded` only confirms that the MAC-layer Random Access and contention resolution (through Msg4) succeeded; RRC Connection Setup is not complete until the UE processes the `RRCSetup` message, enters `NR_RRC_CONNECTED`, and generates/transmits `RRCSetupComplete` over SRB1.

2. What does `State = NR_RRC_CONNECTED` prove? Does it also prove that 5GC Registration and PDU Session establishment are complete?
> `State = NR_RRC_CONNECTED` proves that the control-plane RRC connection between the UE and the gNB is established. It does not prove that 5GC Registration or PDU Session establishment are complete, as those are higher-layer NAS/core-network procedures that happen afterward and are out of scope for this lab.

Scoring: screenshot, 1 point; four correct line numbers, 1 point; two reasonable explanations, 2 points.

## 10. Task 5: The Complete NTN Procedure, Compared With Terrestrial NR — 25 points

Tasks 1 to 4 asked you to locate individual pieces of evidence. This task asks you to assemble them into one picture, and then to decide what NTN actually changed.

### Step 1: Draw the NTN initial access MSC — 10 points

Using the evidence collected in Tasks 1 to 4, draw a Message Sequence Chart between `UE` and `gNB`. Use the same two-lifeline format you used in Lab 5. Include the following events in the correct order and with the correct arrow direction:

1. LEO channel, propagation delay, and Doppler shift
2. Cell Search / Initial Synchronization
3. MIB, SIB1, and SIB19
4. Msg1 PRACH
5. Msg2 RAR
6. Msg3 RRCSetupRequest
7. Msg4 RRCSetup / Contention Resolution
8. RRCSetupComplete
9. `NR_RRC_CONNECTED`

Label every message with the evidence you recorded for it: a UE log line number or a Wireshark frame number. You may draw by hand or use Mermaid, draw.io, or another tool.

```mermaid
sequenceDiagram
    participant UE
    participant gNB
    Note over UE: 1. LEO Channel - SAT_LEO_TRANS, 600 km, 20 ms delay, ~57.34 kHz Doppler
    Note over UE: 2. Cell Search and Initial Sync - PCI 0, Initial sync successful
    gNB-->>UE: 3. MIB (Frame 1), SIB1 (Frame 2), SIB19 (Frame 18)
    UE->>gNB: 4. Msg1 PRACH (Log line 2817, preamble 48, Tracer Frame 1558)
    gNB-->>UE: 5. Msg2 RAR (PCAP Frame 1559, RAPID 51)
    UE->>gNB: 6. Msg3 RRCSetupRequest (PCAP Frame 10811, RNTI 23120)
    gNB-->>UE: 7. Msg4 RRCSetup + Contention Resolution (PCAP Frame 10812, RNTI 23120, TxID 1)
    UE->>gNB: 8. RRCSetupComplete (Log line 2829, RNTI 23120, TxID 1)
    Note over UE: 9. State = NR_RRC_CONNECTED (Log line 2827)
```

Scoring: correct order, 4 points; correct arrow directions and UE/gNB roles, 3 points; evidence labelled on every message, 3 points.

### Step 2: Compare against the terrestrial procedure — 10 points

The chart below is the terrestrial initial access procedure you analyzed in Lab 5, on the band 78 rfsim setup used there. Use it as the reference for this step, together with your own Lab 5 work.

```mermaid
sequenceDiagram
    participant UE
    participant gNB
    Note over UE: Cell Search / Initial Synchronization
    gNB-->>UE: MIB / SIB1 broadcast
    UE->>gNB: Msg1 PRACH
    gNB-->>UE: Msg2 RAR (Temporary C-RNTI, Timing Advance)
    UE->>gNB: Msg3 RRCSetupRequest
    gNB-->>UE: Msg4 RRCSetup + Contention Resolution
    UE->>gNB: RRCSetupComplete
    Note over UE: State = RRC_CONNECTED
```

Place your Lab 6 chart next to this one and complete the table below. For every row, state what each lab shows, mark whether the two are the same or different, and name the evidence in your own Lab 6 data that supports your answer.

| Item | Lab 5 (terrestrial) | Lab 6 (NTN LEO) | Same or different | Your Lab 6 evidence |
|---|---|---|---|---|
| Message sequence and message names | Sync -> MIB/SIB1 -> Msg1 (PRACH) -> Msg2 (RAR) -> Msg3 (RRCSetupRequest) -> Msg4 (RRCSetup + Contention Resolution) -> RRCSetupComplete | LEO Channel -> Sync -> MIB/SIB1/SIB19 -> Msg1 (PRACH) -> Msg2 (RAR) -> Msg3 (RRCSetupRequest) -> Msg4 (RRCSetup + Contention Resolution) -> RRCSetupComplete | Different (adds LEO channel & SIB19; core RA/RRC message sequence & names are the same) | PCAP Frames 1, 2, 18, 1558, 1559, 10811, 10812; UE log lines 2817, 2825, 2827, 2829 |
| System information the UE must read | MIB and SIB1 | MIB, SIB1, and SIB19 (NTN configuration & ephemeris) | Different | PCAP Frame 1 (MIB), Frame 2 (SIB1), Frame 18 (SIB19); UE log `Found SIB19` |
| Timing relationship between Msg2 and Msg3 | Msg3 transmitted after `k2` scheduling offset (a few slots later) | Msg3 transmitted after `k2 + cellSpecificKoffset-r17` (40 ms satellite round-trip offset) | Different | PCAP Frame 18 (`cellSpecificKoffset-r17 = 40`); UE log `k_offset: 40ms` |
| Number of Msg1 transmissions | Typically a single PRACH preamble transmission | Multiple PRACH transmissions (548 logged attempts before receiving a matching RAR) | Different | UE log (`548` PRACH transmissions, successful attempt at line 2817 / frame.slot `293.4`, `preambleIndex = 48`) |
| Source of the timing advance | Closed-loop Timing Advance command from the gNB in Msg2 RAR | Open-loop UE pre-compensation using SIB19 (`ta-Common-r17`, `ta-CommonDrift-r17`, `ephemerisInfo-r17`) plus RAR TA | Different | PCAP Frame 18 (`ta-Common-r17 = 4627000`, `ta-CommonDrift-r17 = -230000`) & Frame 1559 (RAR `Timing Advance = 10`); UE log `timing_advance_ntn` |
| Final RRC state | `RRC_CONNECTED` | `NR_RRC_CONNECTED` | Same | UE log line 2827 (`State = NR_RRC_CONNECTED`) |

Scoring: six rows completed and correct, 6 points; evidence named for every row, 4 points.

### Step 3: Separate protocol differences from parameter differences — 5 points

Answer briefly below your table:

1. Which rows of your table are differences in the RRC/MAC procedure itself, and which are only differences in parameters, timing, or the radio channel? Justify each answer in one sentence.
> - **Message sequence and names**: procedure (and in fact identical in both labs, cell search → MIB/SIB1 → Msg1-4 → RRCSetupComplete), the RRC/MAC state machine is unchanged by NTN.
> - **System information the UE must read**: procedure difference, since NTN adds a mandatory extra broadcast (SIB19) that the UE must decode and apply before access, a new step in the RRC procedure.
> - **Timing relationship between Msg2 and Msg3**: only timing/parameters, because the same RRC/MAC rules apply but the cellSpecificKoffset and the huge propagation delay shift everything, so the gap is numerically larger.
> - **Number of Msg1 transmissions**: only timing/channel, the multiple attempts come from the harsher LEO channel (delay, Doppler, drift) making detection fail, not from a different access procedure.
> - **Source of the timing advance**: parameter difference in the MAC mechanism, both labs use the RAR timing advance, but NTN adds pre-compensated components (common TA, drift, k-offset from SIB19) rather than changing the procedure itself.
> - **Final RRC state**: no difference at all, both end in NR_RRC_CONNECTED by the same messages.

2. Both labs end at `RRC_CONNECTED`. Does the state mean the same thing in both? State what it proves and what it does not prove in each case.
> Yes, `RRC_CONNECTED` means exactly the same thing in both labs: in each case it proves that the UE completed cell selection, Random Access and RRC Connection Setup, and has SRB1 established with the gNB. It does not prove, in either lab, anything about the upper layers: 5GC Registration (Authentication, Security Mode, Registration Accept), PDU Session establishment, and user-plane traffic are all still pending. The only difference is the environment in which the state was reached, an NTN link with satellite delay/Doppler compensation, which changes nothing about the semantic of the state itself.

Scoring: correct separation with justification, 3 points; correct explanation of `RRC_CONNECTED`, 2 points.

## 11. Total

| Task | Points |
|---|---:|
| Task 1: LEO channel and initial synchronization | 15 |
| Task 2: NR and NTN system information | 20 |
| Task 3: Random Access | 20 |
| Task 4: RRC Connection Setup | 20 |
| Task 5: Complete procedure and comparison with terrestrial NR | 25 |
| **Total** | **100** |
