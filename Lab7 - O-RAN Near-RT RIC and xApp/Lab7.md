# Lab 7: O-RAN Near-RT RIC and xApp

> [!NOTE]
> Lubin OUISSE  
> **E11502007**
>   
> For this lab I used the files I generated on Abel's computer as I can't use the right environment using my own. All the other analysis and question answers are my own. 

## 1. Lab Objectives

In the earlier 5G labs you connected a UE, a gNB, and the 5G Core. This lab adds
the O-RAN control plane and then uses it to observe live radio measurements.

The procedure is:

```text
E2 Setup          gNB is discovered by the Near-RT RIC
→ E42 Setup       xApp connects to the RIC and discovers the gNB
→ KPM Subscription  xApp asks for periodic measurements
→ KPM Indication    measurement reports arrive at the xApp
→ Idle / DL / UL    measured values follow the traffic direction
```

This lab ends when you have compared KPM values across three traffic
conditions. It does **not** cover RAN control: no xApp in this lab changes the
scheduler or any resource allocation. Task 5 asks you to prove that from your
own evidence.

After this lab you should be able to:

1. Distinguish the E2 and E42 interfaces, and name which component sits at each end.
2. Prove from both sides that E2 Setup completed.
3. Trace one identity value from the gNB configuration to the RIC and to the xApp.
4. Distinguish an advertised capability, a received measurement, and a control action.

## 2. Files Produced in This Lab

All four logs come from the same session.

| File | Purpose |
|---|---|
| `lab7-artifacts/ric.log` | Near-RT RIC: E2 Setup reception, accepted RAN Functions. |
| `lab7-artifacts/gnb.log` | gNB: E2 Agent initialization, E2 Setup transmission and response. |
| `lab7-artifacts/xapp-hw.log` | Hello World xApp: E42 Setup and E2 node discovery. |
| `lab7-artifacts/xapp-kpm.log` | KPM xApp: subscription and measurement reports. |

## 3. Prerequisites

This lab follows the default procedures documented by OAI and FlexRIC, so each
tool runs from its own directory: the OAI gNB and UE from
`cmake_targets/ran_build/build`, and the FlexRIC RIC and xApps from
`openair2/E2AP/flexric`.

**Every code block starts with `cd ~/openairinterface5g` and walks to the
directory it needs.** Copy each block whole and it will work; do not paste
just one line of it.

Logs always go to `lab7-artifacts/` in the OAI root. Because both working
directories are three levels below the root, the log paths inside the blocks
are all `../../../lab7-artifacts/`.

### 3.1 Environment requirements

The commands in this lab are the standard ones from the OAI and FlexRIC
documentation, but they have specific environment requirements. They do not run
on any Linux distribution as-is.

| Item | Requirement | How to check |
|---|---|---|
| Distribution | On OAI's supported list (below) | `cat /etc/os-release` |
| gcc (for building FlexRIC) | **10, 12 or 13; must not be 11** | `gcc --version` |
| CMake | 3.16 or newer | `cmake --version` |
| sudo | Required (package install, FlexRIC install, running gNB/UE) | `sudo -v` |
| Docker and Docker Compose | Required (the Core, and Task 4's iperf3 endpoint) | `docker ps` |

### 3.2 environment setup

These steps are required once per machine. If someone has already prepared your
environment, confirm each one rather than running it blindly.

FlexRIC is a git submodule and is **not** present in a fresh clone:

```bash
cd ~/openairinterface5g
git submodule update --init --recursive
ls openair2/E2AP/flexric | head
```

The last command must list source files. An empty directory means the submodule
was not initialized and nothing later in this lab will build.

Build OAI with the E2 Agent enabled. `-I` installs system packages and is
only needed the first time; omit it on later rebuilds:

```bash
cd ~/openairinterface5g/cmake_targets
./build_oai -I -w SIMU --gNB --nrUE --build-e2
```

Confirm the E2 Agent was actually compiled in:

```bash
cd ~/openairinterface5g
grep '^E2_AGENT' cmake_targets/ran_build/build/CMakeCache.txt
```

You must see `E2_AGENT:STRING=ON`.

```bash
cd ~/openairinterface5g/openair2/E2AP/flexric
cmake -S . -B build
cmake --build build -j"$(nproc)"
sudo cmake --install build
```

### 3.3 Confirm the gNB configuration

This lab uses:

```text
ci-scripts/conf_files/gnb.sa.band78.106prb.rfsim.conf
```

Confirm that it contains an `e2_agent` section. A stock OAI checkout does
**not** have one, so this block may need to be added:

```bash
cd ~/openairinterface5g
grep -n -A 4 'e2_agent' ci-scripts/conf_files/gnb.sa.band78.106prb.rfsim.conf
```

The expected content is:

```conf
e2_agent = {
  near_ric_ip_addr = "127.0.0.1";
  sm_dir = "/usr/local/lib/flexric/";
};
```

Do not use `gnb.sa.band78.106prb.rfsim.flexric.conf`. Its Core-network settings
and its RIC address do not match this teaching environment.

### 3.4 Confirm the UE identity matches the Core

Tasks 3 to 5 need a UE with a PDU session, so the UE credentials must match a
subscriber provisioned in your Core database. Check `ue.conf`:

```bash
cd ~/openairinterface5g
grep -n -A 5 'uicc0' targets/PROJECTS/GENERIC-NR-5GC/CONF/ue.conf
```

The IMSI, key, and OPc must match the subscriber your Core was provisioned
with. If they do not, the UE will reach `RRC_CONNECTED` but will never obtain
`oaitun_ue1`, and no UE-level KPM report will contain useful values.

## 4. Start the System and Collect Data

### 4.1 Create the output directory

```bash
cd ~/openairinterface5g
mkdir -p lab7-artifacts
```

Writing logs here, rather than to `/tmp`, avoids a common mistake: both the
gNB and the UE run under `sudo`, so the log files they create are owned by
root. If you later write to the same path without `sudo` (for example,
re-running a command and forgetting to add it), the write will fail with a
permission error.

Start the components in this order. Each terminal stays running.

```text
Core (already running) → Terminal A: RIC → Terminal B: gNB
→ Terminal C: UE → Terminal D: xApps → Terminal E: iperf3
```

### 4.2 Terminal A: Near-RT RIC

From the `openair2/E2AP/flexric` directory:

```bash
cd ~/openairinterface5g/openair2/E2AP/flexric
stdbuf -oL -eL ./build/examples/ric/nearRT-RIC \
  2>&1 | tee ../../../lab7-artifacts/ric.log
```

### 4.3 Terminal B: gNB with E2 Agent

Open a new terminal, go to `cmake_targets/ran_build/build`, then run:

```bash
cd ~/openairinterface5g/cmake_targets/ran_build/build
sudo -E env RFSIMULATOR=server stdbuf -oL -eL ./nr-softmodem \
  -O ../../../ci-scripts/conf_files/gnb.sa.band78.106prb.rfsim.conf \
  --rfsim \
  --gNBs.plmn_list.mcc 208 \
  --gNBs.plmn_list.mnc 95 \
  --gNBs.tracking_area_code 40960 \
  --gNBs.amf_ip_address.ipv4 192.168.70.132 \
  --gNBs.NETWORK_INTERFACES.GNB_IPV4_ADDRESS_FOR_NG_AMF 192.168.70.129 \
  --gNBs.NETWORK_INTERFACES.GNB_IPV4_ADDRESS_FOR_NGU 192.168.70.129 \
  2>&1 | tee ../../../lab7-artifacts/gnb.log
```

The PLMN, TAC and AMF address in the configuration file are OAI's own CI values
and do not match this course's core, so they are overridden on the command line.
Match these to your own core rather than copying them:

| Parameter | Value in the file | This course's core |
|---|---|---|
| MCC / MNC | 208 / 99 | 208 / 95 |
| TAC | 1 | 40960 |
| AMF address | 192.168.71.132 | 192.168.70.132 |
| gNB's own address | 192.168.71.140 | 192.168.70.129 |

Do not override `gNB_ID = 0xe00`; Task 1 uses it.

> The numbers in the "This course's core" column above are only valid for this
> particular course's Core. If you are running this lab against your own Core,
> or the Core has been rebuilt since the last session, re-check the AMF
> address and the gNB's own address yourself (usually found in the Core's
> configuration, or with `docker inspect`). Do not copy the numbers in this
> guide.

Wait until the gNB reports that the E2 Setup Response was received before
continuing.

> If you restart the RIC at any point, restart the gNB afterwards. The gNB
> sends its E2 Setup Request only at startup, so a new RIC process will not
> know about an already-running gNB.

### 4.4 Terminal C: NR UE

The gNB computes the UE's center frequency from its configuration file at
startup and prints it to its own log. **Check this line first — do not copy
any number that has appeared anywhere in this guide.** The value comes from
the configuration file's `absoluteFrequencySSB`, and it will be different if
you use a different configuration file or a different PRB/band setting:

```bash
cd ~/openairinterface5g
grep 'Command line parameters for OAI UE' lab7-artifacts/gnb.log
```

You should see a line like this:

```text
[GNB_APP] Command line parameters for OAI UE: -C 3319680000 -r 106 --numerology 1 --band 78 --ssb 516
```

Copy the number after `-C` and use it in place of `<FROM_GNB_LOG>` below, then
open a new terminal, go to `cmake_targets/ran_build/build`, and run:

```bash
cd ~/openairinterface5g/cmake_targets/ran_build/build
sudo -E RFSIMULATOR=127.0.0.1 stdbuf -oL -eL ./nr-uesoftmodem \
  -O ../../../targets/PROJECTS/GENERIC-NR-5GC/CONF/ue.conf \
  --rfsim -r 106 --numerology 1 --band 78 -C <FROM_GNB_LOG> \
  2>&1 | tee ../../../lab7-artifacts/ue.log
```

### 4.5 Confirm the UE has a PDU session

In Terminal E:

```bash
ip -br addr show oaitun_ue1
```

Record the UE IP address. Without this interface, Task 4 cannot be completed.

## 5. Submission Format

For every item, submit the screenshot **and** a short explanation.

## 6. Task 1: E2 Setup and gNB Identity — 25 points

### Step 1: Read the configured identity — 8 points

```bash
cd ~/openairinterface5g
grep -nE 'gNB_ID|mcc =|mnc =|near_ric_ip_addr|sm_dir' ci-scripts/conf_files/gnb.sa.band78.106prb.rfsim.conf
```

Complete the table:

```text
gNB_ID (hexadecimal) = 0xe00
MCC = 208 (file) / 001 (CLI)    MNC = 99 (file) / 01 (CLI)
Near-RT RIC IP = 127.0.0.1
SM library path = /usr/local/lib/flexric/
```

The gNB ID is hexadecimal, but the RIC and xApp print it in decimal. Convert it
and include the command and its output in your report:

```bash
printf '%d\n' 0xVALUE
```

```text
gNB_ID in decimal = 3584
```

Briefly answer: how do a hexadecimal gNB ID and a decimal RIC Node ID identify
the same gNB?
> They are the same number written in two notations. The configuration file stores `gNB_ID = 0xe00` in hexadecimal, and the E2 Agent sends that value unchanged inside the E2 Setup Request; the RIC simply prints it in decimal, so `0xe00` = 3584. Converting with `printf '%d\n' 0xe00` confirms the match: one configured value, two representations, one gNB identity across both logs.

Scoring: completed table, 3 points; conversion command and output, 2 points;
explanation, 3 points.

### Step 2: gNB-side evidence — 8 points

```bash
cd ~/openairinterface5g
grep -naEi 'E2 NODE|E2 AGENT|E2.?SETUP' lab7-artifacts/gnb.log
```

Find and record:

```text
E2 Agent initialization: RIC address = 127.0.0.1, and port = 36421
Line showing E2 SETUP-REQUEST tx = line 136
Line showing E2 SETUP RESPONSE rx = line 137
```

Submit one screenshot showing both the `tx` and the `rx` line. Briefly answer:

#### Terminal
<img width="1045" height="452" alt="image" src="https://github.com/user-attachments/assets/8964a7b9-a50d-48d9-876e-9e1665c638ff" />

From the gNB's point of view, what do `tx` and `rx` mean here?
> `tx` (transmit) means the gNB sent the message out on its E2 interface: the `E2 SETUP-REQUEST tx` line is the gNB initiating the association toward the Near-RT RIC. `rx` (receive) means the gNB received a message on that interface: the `E2 SETUP RESPONSE rx` line is the RIC's reply arriving back at the gNB. So from the gNB's side, `tx` = "I sent", `rx` = "I received", and together they show the gNB's half of the handshake completed.

Scoring: screenshot, 3 points; three fields, 2 points; explanation, 3 points.

### Step 3: RIC-side evidence and why both sides are needed — 9 points

```bash
cd ~/openairinterface5g
grep -naEi 'E2[ _-]SETUP[ _-]REQUEST|Accepting RAN function' lab7-artifacts/ric.log
```

Record:

```text
RIC E2 SETUP-REQUEST rx = line 16
PLMN reported by the RIC = PLMN 1. 1 (MCC 001, MNC 01)
Node ID reported by the RIC = 3584
RAN type reported by the RIC = ngran_gNB
One accepted RAN Function = ORAN-E2SM-KPM (line 17)
```

Complete this table: 

| E2 Setup event | Which log proves it | What it establishes |
| --- | --- | --- |
| gNB transmits E2 Setup Request | `lab7-artifacts/gnb.log`, `E2 SETUP-REQUEST tx` line (line 136 from Step 2) | The gNB initiated the E2 association toward the Near-RT RIC at 127.0.0.1 |
| RIC receives E2 Setup Request | `lab7-artifacts/ric.log`, line 16 | The message arrived; the RIC read the gNB's identity: Node ID 3584, PLMN 001/01, RAN type ngran_gNB |
| RIC accepts advertised RAN Function(s) | `lab7-artifacts/ric.log`, lines 17–24 (e.g. line 17: RAN function ID 2, ORAN-E2SM-KPM) | The RIC registered the gNB's service models, so xApps can subscribe to them |
| gNB receives E2 Setup Response | `lab7-artifacts/gnb.log`, `E2 SETUP RESPONSE rx` line (line 137 from Step 2) | The setup completed round-trip; the gNB knows the association is established |

Briefly answer:

1. Does the Node ID in the RIC log match the decimal value you computed in
   Step 1? What does that match prove?
> Yes. Step 1's conversion `printf '%d\n' 0xe00` gives **3584**, exactly the Node ID the RIC printed on `ric.log` line 16. This proves the identity trace end to end: one value set in the gNB configuration file (`gNB_ID = 0xe00`) appears as a hexadecimal field on the gNB side and as the same decimal Node ID on the RIC side, so the RIC is genuinely connected to *our* gNB, not some other E2 node.

2. Why is the gNB-side `tx` line alone not sufficient to prove that E2 Setup
   completed?
> The `tx` line only proves the gNB *sent* the request. It says nothing about delivery or acceptance: the RIC could have been down, unreachable, or could have rejected the advertised RAN functions. Only the RIC-side evidence (line 16: request received, lines 17–24: RAN functions accepted) plus the gNB receiving the E2 Setup Response prove the full round trip. That is why both sides' logs are needed: each log alone covers only half of the handshake.

#### Terminal
<img width="944" height="385" alt="image" src="https://github.com/user-attachments/assets/08f18daa-2661-47dc-9911-766e4fd527cd" />
  
> Most answers are found in line 16. 

Scoring: screenshot, 2 points; five fields, 2 points; completed table, 2 points;
two explanations, 3 points.

## 7. Task 2: E42 Setup and E2 Node Discovery — 15 points

Open Terminal D, go to `openair2/E2AP/flexric`, then build and run the Hello
World xApp:

```bash
cd ~/openairinterface5g/openair2/E2AP/flexric
cmake --build build --target xapp_hw -j"$(nproc)"

./build/examples/xApp/c/helloworld/xapp_hw \
  2>&1 | tee ../../../lab7-artifacts/xapp-hw.log
```

Submit **one** screenshot of the xApp output containing all four items below.
Highlight each one.

<img width="746" height="159" alt="image" src="https://github.com/user-attachments/assets/8801b47d-7daa-4d39-826f-a3a80dab839d" />

| Required item in the screenshot | Points |
|---|---:|
| E42 Setup Request transmission and E42 Setup Response reception | 4 |
| The line reporting the number of connected E2 nodes | 3 |
| The `E2 node 0 info` line, including PLMN and RAN type | 3 |
| The line listing supported RAN Function IDs | 2 |

Record:

```text
Connected E2 nodes = 1
nb_id reported by the xApp = 3584
Supported RAN Function IDs = 2, 3, 142, 143, 144, 145, 146, 148
```

Briefly answer below the screenshot:

1. Does the xApp `nb_id` match the RIC Node ID from Task 1? Which three places
   does this one configured value now appear in?
> Yes. The xApp's `nb_id` is **3584**, the same value the RIC reported as Node ID on `ric.log` line 16, which itself came from `gNB_ID = 0xe00` in the gNB configuration file. This one configured value now appears in three places: (1) the gNB configuration file as hexadecimal `0xe00`, (2) the RIC log as decimal Node ID **3584**, and (3) the xApp log as `nb_id` **3584**, proving a single identity flows from config → RIC → xApp.

2. The xApp connects to the RIC, not to the gNB. Why? Name the interface at
   each end.
> Because in the O-RAN architecture the xApp only ever talks to the Near-RT RIC, never directly to the gNB: the RIC is the broker that already knows the connected E2 nodes and forwards subscriptions and indications. The xApp side of this link is the **E42 interface** (xApp ↔ Near-RT RIC), and the gNB side is the **E2 interface** (gNB's E2 Agent ↔ Near-RT RIC). The gNB value reaches the xApp only because the RIC learned it over E2 Setup and hands it to the xApp over E42 Setup / node discovery.

Scoring: screenshot with four items, 12 points; two explanations, 3 points.

## 8. Run One KPM Measurement Session (data collection, not graded)

Task 3 and Task 4 both analyse the **same log**, produced by the single run in
this section. Collect the data first, then answer the questions.

### 8.1 Build the KPM monitoring xApp

```bash
cd ~/openairinterface5g/openair2/E2AP/flexric
cmake --build build --target xapp_kpm_moni -j"$(nproc)"
```

### 8.2 Prepare the traffic generator

In Terminal E, start the iperf3 server inside the external DN container and find
its current address:

```bash
docker exec -d oai-ext-dn iperf3 -s
docker exec oai-ext-dn ss -lntp | grep 5201

EXT_DN_IP=$(docker inspect -f \
  '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' oai-ext-dn)
echo "$EXT_DN_IP"
```

`LISTEN` on port `5201` means the server is ready. Do not assume a fixed
address: the container may receive a different IP after a Core restart. Use the
value `echo` printed in every command below.

Then store the UE address in a variable as well. The UE must already be
running with an `oaitun_ue1` interface, from Sections 4.4 and 4.5:

```bash
UE_IP=$(ip -br addr show oaitun_ue1 | awk '{print $3}' | cut -d/ -f1)
echo "$UE_IP"
```

```text
External DN IP = ______
UE IP = ______
```

> **Both variables exist only in the terminal that set them.** The `iperf3`
> commands in Section 8.3 must run in that **same terminal** (Terminal E). If
> you switch terminals, or see `Unable to connect to server`, check with
> `echo "$UE_IP" "$EXT_DN_IP"` and re-run the two commands above if needed.

### 8.3 Run the 100-second measurement

In Terminal D, start the KPM xApp:

```bash
cd ~/openairinterface5g/openair2/E2AP/flexric

XAPP_DURATION=100 stdbuf -oL -eL \
  ./build/examples/xApp/c/monitor/xapp_kpm_moni \
  2>&1 | tee ../../../lab7-artifacts/xapp-kpm.log
```

Then follow this timeline in Terminal E:

| Time after the xApp starts | Action | Sample |
|---|---|---|
| 0 – 15 s | Do nothing | **Idle** |
| about 15 s | `iperf3 -B $UE_IP -c $EXT_DN_IP -R -t 30` | **DL** |
| when it finishes | wait a few seconds | — |
| about 55 s | `iperf3 -B $UE_IP -c $EXT_DN_IP -t 30` | **UL** |
| until 100 s | let the xApp finish | — |

`-R` is reverse mode: the external DN sends data to the UE, which is
**downlink**. Without `-R`, the UE sends to the external DN, which is
**uplink**.

**Save both iperf3 summaries**; Task 4 needs them.

### 8.4 Searching the log afterwards

```bash
cd ~/openairinterface5g
grep -n 'SUBSCRIPTION' lab7-artifacts/xapp-kpm.log
grep -n -A 10 'UE ID type' lab7-artifacts/xapp-kpm.log | less
```

> Run this section once. If something goes wrong and you need to repeat it,
> **redo 8.2 and 8.3 together**, not just the xApp, or the three conditions
> will not line up in time. Rename the old
> `lab7-artifacts/xapp-kpm.log` first so the two runs do not mix.

## 9. Task 3: KPM Subscription and Indication — 20 points

This task analyses `lab7-artifacts/xapp-kpm.log`, produced in Section 8.

### Step 1: Subscription evidence — 10 points

Find lines equivalent to:

```text
[xApp]: E42 RIC SUBSCRIPTION REQUEST tx RAN_FUNC_ID 2 ...
[xApp]: SUBSCRIPTION RESPONSE rx
```

Record:

```text
RAN_FUNC_ID used = 2
Which Service Model is that ID? = ORAN-E2SM-KPM
```

Submit one screenshot containing both lines. Seeing more than one
request/response pair is normal: the example xApp subscribes to more than one
report style.

<img width="633" height="141" alt="image" src="https://github.com/user-attachments/assets/7f528f42-ad8a-4d74-8812-e3fabbaf64f2" />

Briefly answer: in Task 1 the RIC accepted this RAN Function during E2 Setup.
What does the subscription here add that E2 Setup did not already prove?
> E2 Setup only proved a **capability**: the gNB advertised RAN Function ID 2 (`ORAN-E2SM-KPM`) and the RIC accepted it, i.e. "this gNB *can* report KPM measurements". The subscription proves an **agreement to actually deliver data**: the xApp asks the RIC for specific KPM report styles at a specific period, and the RIC confirms with a Subscription Response. Without it, no measurement would ever be sent. In short: E2 Setup = "what the gNB supports", subscription = "what will actually be reported, to whom, and how often".

Scoring: screenshot, 4 points; two fields, 2 points; explanation, 4 points.

### Step 2: KPM Indication evidence — 10 points

Find one **UE-level** report containing:

```text
KPM ind_msg ...
UE ID type = ...
DRB.UEThpDl = ...
DRB.UEThpUl = ...
```

The xApp also prints long reports beginning with `CARR.PDSCHMCSDist[...]`.
Those are cell-level MCS-distribution reports. They are valid KPM data, but do
not use them for this lab.

Submit one screenshot showing `KPM ind_msg` and at least two KPI values.

<img width="489" height="198" alt="image" src="https://github.com/user-attachments/assets/e017aac5-aa09-46b9-9797-e6ba712b3e7d" />

Briefly answer:

1. What does the arrival of a KPM Indication prove that a Subscription
   Response alone does not?
> A Subscription Response is only a control-plane acknowledgement: "your request was accepted". It proves nothing was actually measured yet. The arrival of a `KPM ind_msg` proves the full data path works end to end: the gNB is really measuring, encoding and sending periodic reports, and they flow gNB → RIC → xApp. In short: the Subscription Response proves the *agreement*, the KPM Indication proves the *data delivery* it promised.

2. Which two KPI values did you pick, and what does each measure?
> From report 35 (`xapp-kpm.log`): `DRB.UEThpDl = 30355.46 [kbps]` and `DRB.UEThpUl = 272.62 [kbps]`. `DRB.UEThpDl` measures this UE's downlink Data Radio Bearer throughput (data the gNB delivers toward the UE), and `DRB.UEThpUl` measures the same UE's uplink DRB throughput (data the UE sends through the gNB). Their ratio in this report confirms the sample was taken during the downlink iperf3 run.

Scoring: screenshot, 4 points; two explanations, 6 points.

## 10. Task 4: Idle, DL and UL Comparison — 25 points

All three samples come from the **one** xApp run in Section 8, so the
subscription and the reporting period are identical across them.

### Step 1: The three-condition table — 10 points

Select one representative UE-level report per condition and complete:

| Condition | `DRB.UEThpDl` | `DRB.UEThpUl` | `RRU.PrbTotDl` | `RRU.PrbTotUl` | Report number |
| --- | --- | --- | --- | --- | --- |
| Idle | 0.00 [kbps] | 0.00 [kbps] | 0 [%] | 0 [%] | 5 |
| DL (`-R`) | 30355.46 [kbps] | 272.62 [kbps] | 28 [%] | 8 [%] | 35 |
| UL (no `-R`) | 183.48 [kbps] | 26962.24 [kbps] | 0 [%] | 99 [%] | 65 |

Scoring: completed table with three conditions, 7 points; report numbers
identified, 3 points.

### Step 2: Downlink evidence — 6 points

> For this step, I can't do it on my own because the experiment wasn't running on my computer so I will be using Abel's screenshots. 

Submit one screenshot of a UE-level KPM report taken during the DL run, plus
the matching iperf3 summary. 

<img width="900" height="273" alt="task32" src="https://github.com/user-attachments/assets/99ed13a3-915b-43df-acda-f4c6daeba050" />

<img width="875" height="81" alt="task42" src="https://github.com/user-attachments/assets/80e72fc9-4cf7-423b-8fac-938bf91fc035" />

Briefly explain which values show that the
direction is downlink.
> Three values point down. `DRB.UEThpDl = 31099.16 [kbps]` is ~100× larger than `DRB.UEThpUl = 266.09 [kbps]`, so throughput flowed toward the UE. `RRU.PrbTotDl = 30 [%]` vs `RRU.PrbTotUl = 7 [%]` shows the scheduler allocated mostly downlink PRBs (the 7% uplink is TCP ACK / control traffic). `DRB.PdcpSduVolumeDL = 31 [Mb]` vs `DRB.PdcpSduVolumeUL = 0 [Mb]` confirms the data volume itself was downlink. The iperf3 summary agrees: ~30.9 Mbits/sec at the receiver matches the ~31.1 Mbps `DRB.UEThpDl` in the KPM report.

### Step 3: Uplink evidence — 6 points

> For this step, I can't do it on my own because the experiment wasn't running on my computer so I will be using Abel's screenshots. 

Submit one screenshot of a UE-level KPM report taken during the UL run, plus
the matching iperf3 summary. 

<img width="865" height="218" alt="task431" src="https://github.com/user-attachments/assets/bbbf1f94-04dc-44da-8417-247054251d65" />

<img width="869" height="139" alt="task432" src="https://github.com/user-attachments/assets/ef1ab6c9-3783-479d-a195-3a87267092f2" />

Briefly explain which values show that the
direction is uplink.
> The same three values now point up. `DRB.UEThpUl = 27079.61 [kbps]` is ~100× larger than `DRB.UEThpDl = 278.64 [kbps]`, so throughput flowed from the UE toward the network. `RRU.PrbTotUl = 98 [%]` vs `RRU.PrbTotDl = 1 [%]` shows nearly all PRBs were used in the uplink direction (the 1% downlink residual is ACK / control traffic). `DRB.PdcpSduVolumeUL = 26 [Mb]` vs `DRB.PdcpSduVolumeDL = 0 [Mb]` confirms the data volume itself was uplink. The iperf3 summary agrees: ~26.1 Mbits/sec at the sender matches the ~27.1 Mbps `DRB.UEThpUl` in the KPM report.

### Step 4: Comparison — 3 points

Compare the three rows. State which KPI changed most clearly in each direction.

Two results are expected and are not errors:

- Values in the opposite direction are not zero. TCP acknowledgements, HARQ
  feedback and control signalling all use the other direction.
- UL throughput is lower than DL. This gNB uses a TDD configuration with more
  downlink than uplink resources.

Do not expect the KPM throughput and the iperf3 throughput to be numerically
equal. They are measured at different layers over different time windows.

> Comparing reports 5 (Idle), 25 (DL) and 74 (UL): the DRB throughput KPIs changed most clearly. In the downlink direction, `DRB.UEThpDl` jumped from 0.00 to 31099.16 [kbps] (a ~30 Mbps swing) while `RRU.PrbTotDl` rose from 0 to 30 [%]; in the uplink direction, `DRB.UEThpUl` jumped from 0.00 to 27079.61 [kbps] while `RRU.PrbTotUl` rose from 0 to 98 [%], the single sharpest change in the table. In each direction the throughput KPI of that direction rose by four orders of magnitude while the opposite direction stayed near its idle value.
  
> Two results are expected and are not errors. First, values in the opposite direction are never zero: report 25 still shows `DRB.UEThpUl = 266.09 [kbps]` and report 74 still shows `DRB.UEThpDl = 278.64 [kbps]`, because TCP acknowledgements, HARQ feedback and RRC/SDAP control signalling always use the reverse direction. Second, UL throughput (27.1 Mbps) is lower than DL (31.1 Mbps) because this gNB uses a TDD configuration that allocates more of the frame to downlink than to uplink slots, which is also visible in the PRB numbers.
  
> Finally, the KPM throughputs (~31.1 / ~27.1 Mbps) are close to but not exactly equal to the iperf3 summaries (30.9 Mbit/s DL receiver, 26.1 Mbit/s UL sender), and should not be: KPM measures PDCP/DRB throughput over the gNB's own one-second reporting window, while iperf3 measures TCP goodput over its full 30-second run at the application layer, through different protocol overheads and time windows.

## 11. Task 5: Assemble the Procedure and Find Its Boundary — 15 points

### Step 1: Draw the full MSC — 7 points

Draw a Message Sequence Chart with **three** lifelines, in this order:

```text
KPM xApp        Near-RT RIC        gNB (E2 Agent)
```

Include these messages in the correct order and direction:

1. E2 Setup Request
2. E2 Setup Response
3. E42 Setup Request
4. E42 Setup Response
5. RIC Subscription Request (RAN_FUNC_ID 2)
6. RIC Subscription Response
7. RIC Indication carrying a KPM report (mark that it repeats periodically)

Label every message with your own evidence: a log file and a line number.
You may draw by hand or use Mermaid, draw.io, or another tool.

```mermaid
sequenceDiagram
    participant X as KPM xApp
    participant R as Near-RT RIC
    participant G as gNB (E2 Agent)

    G->>R: 1. E2 Setup Request (Node ID 3584)
    Note over G,R: evidence: gnb.log line 136 (E2 SETUP-REQUEST tx) / ric.log line 16 (rx)
    R-->>G: 2. E2 Setup Response
    Note over G,R: evidence: gnb.log line 137 (E2 SETUP RESPONSE rx)

    X->>R: 3. E42 Setup Request
    Note over X,R: evidence: xapp-hw.log line 22 (tx)
    R-->>X: 4. E42 Setup Response
    Note over X,R: evidence: xapp-hw.log line 23 (rx)

    X->>R: 5. RIC Subscription Request (RAN_FUNC_ID 2 = ORAN-E2SM-KPM)
    Note over X,R: evidence: xapp-kpm.log 
    R-->>X: 6. RIC Subscription Response
    Note over X,R: evidence: xapp-kpm.log 

    loop every reporting period
        R-->>X: 7. RIC Indication (KPM report) — repeats periodically
    end
    Note over X,R: evidence: xapp-kpm.log line 294 (ind_msg), report 25
```

Scoring: correct order, 3 points; correct directions and endpoints, 2 points;
evidence labelled on every message, 2 points.

### Step 2: Separate capability, data and control — 5 points

Complete this table. Every row needs a specific log line as evidence.

| Claim | True in this lab? | Your evidence |
| --- | --- | --- |
| The gNB supports the KPM Service Model | True | `ric.log` line 17: `Accepting RAN function ID 2 with def = ORAN-E2SM-KPM` (advertised by the gNB during E2 Setup) |
| The RIC knows this gNB exists | True | `ric.log` line 16: `E2 SETUP-REQUEST rx from PLMN 1. 1 Node ID 3584 RAN type ngran_gNB` |
| An xApp receives KPM measurements from this gNB | True | `xapp-kpm.log` lines 294–303 (report 25): `KPM ind_msg` with `UE ID type = gNB, amf_ue_ngap_id = 3` and non-zero KPIs (e.g. `DRB.UEThpDl = 31099.16 [kbps]`) |
| An xApp changed the gNB scheduler | False | No RIC Control Request / Control Response appears in any log; `grep -icE 'control' lab7-artifacts/*.log` returns 0 for all four logs. Only Subscription and Indication messages exist |

### Step 3: The message that never appeared — 3 points

On your MSC from Step 1, mark the position where a **RIC Control Request**
would appear if an xApp were controlling the gNB. Use a dashed arrow or a note
to show that it did not occur in your run.

Briefly answer: which log line proves that KPM data reached the xApp, and which
**absent** event proves that no RAN control took place? Explain why the absence
of that event is legitimate evidence in this lab.

> `xapp-kpm.log` line 294 proves the data arrived: `25 KPM ind_msg latency = ...` with the UE-level values that follow (lines 294–303, report 25, e.g. `DRB.UEThpDl = 31099.16 [kbps]`). That is the KPM measurement itself sitting in the xApp's log, so it crossed RIC → xApp.

> The absent event is the **RIC Control Request** (and its Control Response): no E2 Control message appears in any of the four logs, on the MSC it would sit between xApp → RIC → gNB, and it was never sent. This absence is legitimate evidence here because the lab's logs are complete for the path a control action would have to use: every message that did travel (E2 Setup, E42 Setup, Subscription, Indication) appears in exactly these logs, so a Control Request, if any xApp had sent one, would necessarily appear the same way. On top of that, the xApps used in this lab (helloworld and the KPM monitor) are read-only by design: they only subscribe and receive reports, and although the gNB advertised the control-capable RAN function 3 (`ORAN-E2SM-RC`, `ric.log` line 18), nothing ever invoked it. Absence of an event on a fully-instrumented path, with the tooling incapable of producing it, is positive proof that no RAN control took place.

## 12. Total

| Task | Points |
|---|---:|
| Task 1: E2 Setup and gNB identity | 25 |
| Task 2: E42 Setup and E2 node discovery | 15 |
| Task 3: KPM subscription and indication | 20 |
| Task 4: Idle, DL and UL comparison | 25 |
| Task 5: Full procedure and its boundary | 15 |
| **Total** | **100** |

## 13. Clean Up

Stop the components in reverse order: xApp, UE, gNB, RIC. The Core may stay
running.

## 14. When It Doesn't Work: Problems Caused by Environment Differences

The commands in this lab are the standard ones from OAI and FlexRIC
documentation, and should run as-is in a clean environment. But if your
machine also has other software installed, the following issues are the most
common. Work through them from top to bottom:

1. **gcc version mismatch.** Distributions such as Ubuntu 22.04 ship gcc 11 by
   default, and FlexRIC explicitly rejects gcc-11 (see Section 3.1). Switch
   compiler as described in section 1.1.1 of the FlexRIC README. **After
   switching, you must `rm -rf build` before re-running `cmake`**, or CMake
   will reuse the compiler cached from the previous run and the switch will
   have no effect.

2. **A leftover process is holding a port.** This usually happens when a
   previous gNB or UE was not shut down, and the new one fails to start with
   `Address already in use` (typically UDP `2152`). Check for leftover
   processes before starting:

   ```bash
   pgrep -af 'nr-softmodem|nr-uesoftmodem'
   ```

   If something is still running, stop it with `sudo pkill -f nr-softmodem` /
   `sudo pkill -f nr-uesoftmodem` and try again.

3. **The container IP is different from last time.** Docker assigns
   `oai-ext-dn`'s IP (and other containers') at startup, and it can change
   after the Core restarts or the container is rebuilt. This guide already
   handles that with the `$EXT_DN_IP` and `$UE_IP` variables (see Section 8.2),
   but if you split the commands across terminals, the variables will not
   follow you — re-run `echo` to confirm they are still set.

4. **`sudo` asks for a password.** On most teaching machines `sudo` is not
   passwordless. Be ready to type your password when starting the gNB, the UE,
   or running `cmake --install`. If a command appears to hang with no output,
   check whether it is waiting for a password rather than assuming it is
   frozen.

5. **E2 Setup, E42 Setup, and the KPM subscription all look fine, but
   `ping`/`iperf3` do not work at all.** If your machine also runs other
   software that modifies the Linux routing table, iptables, or nftables rules
   (container networking platforms, VPNs, virtualization environments, and
   similar), downlink packets returning to the host can be routed incorrectly
   instead of being delivered to the local `oaitun_ue1` interface. In this
   case, the control plane (E2/E42/subscription) will look completely normal,
   because none of that traffic uses this path — only the actual user-plane
   data fails. A first check:

   ```bash
   ip route get <the UE's IP address>
   ```

   If the result does not point to `oaitun_ue1`, or you know the host is
   running other network management tools (Kubernetes, container networking,
   a VPN client, etc.), this usually requires a change to the host's routing
   rules — it is not an OAI or FlexRIC problem. Ask your TA or system
   administrator for help; do not modify the system's routing configuration
   yourself.

6. **SELinux/AppArmor blocks a socket or the tun interface.** A few
   distributions enable stricter mandatory access control by default, which
   can prevent the rfsimulator socket from being created, or block creation of
   `oaitun_ue1`. If you see a permission-related `Permission denied` in a log
   even though you are sure you used `sudo`, check `dmesg | grep -i avc` or
   `journalctl -b | grep -i apparmor` for related entries.
