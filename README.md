[https://github.com/supersonicjellybean/aspire-es1-531-p7kk-pentium-N3710-Investigation](https://github.com/supersonicjellybean/aspire-es1-531-p7kk-pentium-N3710-Investigation)
### Basic Information (CPU-Z, Windows Task Manager, Vendor information):

| Metric                 | Value                                   |
| ---------------------- | --------------------------------------- |
| Make                   | Acer Aspire ES1-531-P7KK                |
| Processor              | Intel Pentium N3710                     |
| Base Frequency         | 1600MHz                                 |
| Burst Frequency        | 2560MHz                                 |
| RAM                    | 1x4096MB DDR3L @ 1600MHz                |
| Primary Storage Device | Toshiba 1TB 5400RPM HDD                 |
| GPU                    | Intel HD 405                            |
| Socket                 | Socket 1170 BGA                         |
| BIOS                   | Insyde Corp. V1.22 (11/30/2016)         |
| CPU-Z Validator ID     | arcgyt                                  |
| Reported Frequency     | 479.8 MHz                               |
| BCLK Frequency         | 79.97 MHz                               |
| Current Multiplier     | 6x                                      |
| VCore                  | 0.45V                                   |
| Microcode Rev.         | 0x408                                   |
| Temperature            | 57 °C / 135 °F                          |
| Windows Version        | Microsoft Windows 10 Professional (x64) |
<div align="center">Table 0A: Basic Information</div>

Observed Fault: The system never appears to reach its regular clock speeds of ~1600MHz and tends to stick to 480MHz on both battery and AC power.

## Hypothesis 1:
CPU-Z reports a BCLK of ~80MHz, which appears abnormal since most Intel chips from this era use a 100MHz BCLK. This suggests either a system-wide clock/bus misconfiguration or a reporting error in CPU-Z tied to the degraded performance state.

### Investigation: 
A CPU-Z Validator report was generated for the target device (available [here](https://valid.x86.fr/arcgyt)) to cross-reference system metrics against three reference machines on the same platform (References [A](https://valid.x86.fr/kgxyxn), [B](https://valid.x86.fr/ctxfls), and [C](https://valid.x86.fr/rx7r0n)).

| Metric             | [Reference A](https://valid.x86.fr/kgxyxn) | [Reference B](https://valid.x86.fr/ctxfls) | [Reference C](https://valid.x86.fr/rx7r0n) | [My Device](https://valid.x86.fr/arcgyt) |
| ------------------ | ------------------------------------------ | ------------------------------------------ | ------------------------------------------ | ---------------------------------------- |
| CPU-Z Validator ID | kgxyxn                                     | ctxfls                                     | rx7r0n                                     | arcgyt                                   |
| Reported Frequency | 2558.95 MHz                                | 2558.95 MHz                                | 2558.95 MHz                                | 479.8 MHz                                |
| BCLK Frequency     | 79.97MHz                                   | 79.97MHz                                   | 79.97MHz                                   | 79.97 MHz                                |
| Current Multiplier | 32x (maximum)                              | 32x (maximum)                              | 32x (maximum)                              | 6x (minimum)                             |
| VCore              | 0.86V                                      | 0.98V                                      | 1.00V                                      | 0.45V                                    |
| Microcode Rev.     | 0x411                                      | 0x411                                      | 0x411                                      | 0x408                                    |
| Temperature        | 57 °C / 135 °F                             | 73 °C / 163 °F                             | 85 °C / 185 °F                             | 57 °C / 135 °F                           |
<div align="center">Table 1A: Relevant Data from CPU-Z Validator References A, B, C, and my own report</div>

There are multiple anomalies here, most notably the 6x clock multiplier (corresponds to LFM multiplier), 479.8MHz clock frequency, and the 0.45V VCore reading.

It’s unlikely that the outdated microcode is the reason for the clock issues, as this behavior should’ve been well documented had this been a bug shipped with the many devices that came with this (0x408) microcode revision. The low VCore is likely a symptom of the low multiplier rather than the root cause, because if the system was expecting higher voltages and was being under-supplied power, it’d face kernel panics and general instability, which hasn’t been observed. It is more logical to assume that the OS or the processor itself is enforcing a lower clock speed, and thus VCore scales due to DVFS (Dynamic Voltage and Frequency Scaling).

Comparing the BCLK against multiple systems on the same platform, which all report BCLK to be 80MHz, the BCLK is likely standard for CPUs on this platform.

## Hypothesis 2:
The throttling might be due to Windows mishandling power management, or perhaps due to a misconfigured power plan (unlikely as the issue has persisted for multiple years).

### Investigation:
Despite Windows being configured to lock both the minimum and maximum processor states at 100%, the CPU remained stuck at ~0.48GHz (480MHz). To rule out OS-level power mismanagement, the system was booted into antiX Linux to observe CPU frequency scaling under both idle and stressed workloads using the schedutil and performance governors. If Linux exhibits the same behavior under both governors, OS mismanagement can be eliminated, pointing instead towards some form of throttling enforced by the firmware itself.

To compare Linux scaling behavior against the 480MHz Windows baseline and identify any transient frequency patterns, CPU frequencies were sampled every 0.1 seconds for a total of 3,000 samples (5 minutes) and logged to cpu_freqs.csv using the following Bash script:

```bash
for i in {1..3000}; do
ts=$(date +%s.%3N)
freqs=$(cat /sys/devices/system/cpu/cpu*/cpufreq/scaling_cur_freq | paste
-sd,)
echo "$ts,$freqs" >> cpu_freqs.csv
sleep 0.1
done
```

Graphing the data obtained on a Frequency-Sample chart (source code for python grapher available on project [repo](https://github.com/supersonicjellybean/aspire-es1-531-p7kk-pentium-N3710-Investigation).)

A. Idle (Default Governor)![](assets/Graph%202A.png)
<div align="center">Graph 2A: Frequency-Sample graph under Idle conditions</div>

B. Under load (Default Governor)![](assets/Graph%202B.png)<div align="center">Graph 2B: Frequency-Sample graph under load (Default Governor)</div>

C. Under load (Performance Governor)![](assets/Graph%202C.png)
<div align="center">Graph 2C: Frequency-Sample graph under load (Performance Governor)</div>

On paper, the logger was expected to take exactly 5 minutes to complete its task and terminate. Experimentally, however, it took an average of 553.32 seconds (⁠9 minutes and 13 seconds) due to the overhead of spawning multiple subprocesses per log.

From the data above, we can make a few observations:
1. The issue with CPU frequency was independent of Operating Systems.
2. The logging program was hardwired to take 3000 samples with an interval of 0.1 seconds. However, due to experimental error, every execution had an average interval of 0.164s (Graph 2A), 0.194s (Graph 2B), and 0.195s (Graph 2C). While these seem to be negligible delays, they compounded and resulted in log times almost double what was expected. Due to this, an unintended observation can be made; since stress-ng had been time-set to 5 minutes, graphs 2B and 2C show both the CPU frequency activity under load, and activity immediately after load. Re-evaluating the same graphs in this context, no logs report frequencies over 480MHz for the initial ~1250 samples, which corresponds roughly to the 5 minute mark in the CSV file exported. Anomalously, the CPU Frequency goes above 480MHz only when the system is idle.

## Hypothesis 3:
Since the processor only appears to throttle under C0 states (non-idle), it is possible that when the operating system selects a P-state (performance state) and hands the processor the V/F pair (defines a CPU’s clock speed and the voltage required to run it safely), the processor’s P-Unit refuses and enforces a throttle for some reason.

### Investigation: 
BD_PROCHOT is a hardware safety signal that, in case of a failing/degraded component on the motherboard, can be asserted by the Embedded Controller or said failing component.

PROCHOT# is an active-low electrical signal to the processor. A pull up resistor keeps the PROCHOT#\_CPU line at a stable voltage (either 1.8V or 3.3V) and above VIH (logic high threshold) during normal operation. PROCHOT and BD\_PROCHOT are two different methods of triggering the PROCHOT# trip, which in turn throttles the CPU. BD_PROCHOT is an input to the CPU, whereas when internal PROCHOT is asserted courtesy of the CPU’s internal Digital Thermal Sensors, PROCHOT#\_CPU serves as TX to broadcast to the motherboard that the CPU is throttling.

Regardless of the manner of assertion, when a PROCHOT# trip is active, the processor’s clock speeds are lowered to the minimum allowed frequency (LFM) as a safety mechanism to prevent damage to the system.

Tools exist to ‘disable’ BD_PROCHOT entirely, as it is rather notorious for causing performance issues much like what I was dealing with. However, ThrottleStop, a well known utility for altering CPU behavior, and rather well-known for its ability to ‘disable’ BD_PROCHOT, showed the  “BD_PROCHOT” box to be greyed out and unchecked.

![](assets/Image%203A.png)
<div align="center">Image 3A: ThrottleStop showing greyed out and unchecked “BD_PROCHOT” box</div>

As BD_PROCHOT is a physical safety mechanism, it cannot simply be ‘turned off’. Rather, clearing bit 0 of MSR 0x1FC acts as a logical mask inside the processor, forcing the hardware to ‘ignore’ the BD_PROCHOT signal regardless of the line's physical voltage. Indeed, this is what popular tools like [ThrottleStop](https://www.techpowerup.com/download/techpowerup-throttlestop/) do to ‘disable’ BD_PROCHOT.

Since ThrottleStop greyed out the BD_PROCHOT box, I used another program designed to read, inspect, and modify almost all computer hardware settings, [RWEverything](https://rweverything.com/).

![](assets/Image%203B.png)
<div align="center">Image 3B: RWEverything window showing results of querying MSR 0x1FC</div>

Querying MSR 0x1FC using RWEverything returned a greyed out 64-bit hexadecimal zero value. It was unclear whether the register held a PROCHOT# trip mask or if the program was encountering an error trying to read the register address. Despite cross-referencing dozens of screenshots and forum threads, not a single documented case of such behavior on a Braswell chip was found. However, I coincidentally found the [Intel® 64 and IA-32 Architectures Software Developer Manuals](https://www.intel.com/content/www/us/en/developer/articles/technical/intel-sdm.html), Volume 4: Model-Specific Registers, which detailed available registers on each processor family and their corresponding microarchitecture (here, the 06_4CH family, on the ‘Airmont’ microarchitecture). Indeed, 0x1FC was not listed in any of the tables reflecting my processor. As such, there is not enough information to confirm or deny if BD_PROCHOT is active.

## Hypothesis 4:
It is possible that the frequency throttling is being triggered by other CPU safety mechanisms, like an active power constraint (FORCEPR#) causing the drop in frequency. This can be verified by reading the processor’s MSRs, which are special registers that contain ‘toggles’ and telemetry that reflect the CPU state.

## Investigation: 
Using Intel’s SDM Volume 4, MSRs potentially relevant to throttling, performance states, power limits, performance telemetry, and power consumption were shortlisted.

| Register Name       | Register Address |
| ------------------- | ---------------- |
| IA32_PERF_STATUS    | 0x198            |
| IA32_PERF_CTL       | 0x199            |
| IA32_THERM_STATUS   | 0x19C            |
| MSR_PKG_POWER_LIMIT | 0x610            |
| MSR_PLATFORM_INFO   | 0xCE             |
| MSR_FSB_FREQ        | 0xCD             |
<div align="center">Table 4A: Shortlisted MSRs (sourced from Intel SDM Vol.4, “MSRs in Intel Atom® Processors Based on Airmont Microarchitecture”)</div>

![](assets/Image%204A.png)
<div align="center">Image 4A: RWEverything window showing MSR values</div>

Relevant values from Image 4A will be copied over to Table 4B for reference.

| Register Address | Observed Value<br><br>(CPU 1) | Observed Value<br><br>(CPU 2) | Observed Value<br><br>(CPU 3) | Observed Value<br><br>(CPU 4) |
| ---------------- | ----------------------------- | ----------------------------- | ----------------------------- | ----------------------------- |
| 0x198            | 00007C000000062D              | 00007C000000062D              | 00007C000000103B              | 00007C000000062D              |
| 0x199            | 00007C000000103B              | 00007C000000103B              | 00007C000000103B              | 00007C000000103B              |
| 0x19C            | 00000000882A03CF              | 00000000882503CF              | 00000000882E03CF              | 00000000882E03CF              |
| 0x610            | 001481E0003880A0              | 001481E0003880A0              | 001481E0003880A0              | 001481E0003880A0              |
| 0xCE             | 0000060002001400              | 0000060002001400              | 0000060002001400              | 0000060002001400              |
<div align="center">Table 4B: MSR values captured via RWEverything reflecting hardware throttling triggers</div>

The values in table 4B and Image 4A are 64-bit hexadecimal integers, which are meaningless in their raw form. The Intel SDM Vol 4 provides the bitfields for extracting useful data from these MSRs. Using these bitfields, values from the MSRs can be interpreted as meaningful information as done in table 4C:

| Register Name                   | Value(s)<br><br>(hex)                                            | Bit Field (s)                                                                                                                                                                                                                                                    | Comment(s)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| ------------------------------- | ---------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| MSR_FSB_FREQ<br><br>(0xCD)      | 0000000000000004                                                 | [3:0]                                                                                                                                                                                                                                                            | Scalable Bus Frequency: 0100b<br><br>Corresponds to 80MHz BCLK (SDM Vol. 4 Table 2-11)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| MSR_PLATFORM_INFO<br><br>(0xCE) | 0000060002001400                                                 | [15:8]<br><br>[47:40]                                                                                                                                                                                                                                            | Maximum allowed non-turbo multiplier == 0x14 == 20<br><br>Maximum allowed non-turbo frequency == 20 * 80MHz<br><br>                  == 1600MHz<br><br>Minimum allowed multiplier == 0x06<br><br>                                                 == 6                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| MSR_PKG_POWER_LIMIT (0x610)     | 001481E0003880A0                                                 | [14:0]<br><br>[15]                                                                                                                                                                                                                                               | [14:0] == 0x00A0 == 160<br><br>PL1 = 160 x (scaling factor)<br><br>  <br>Scaling factor is 0.125W here, as is common for modern Intel chips<br><br>  <br><br>PL1 = 20W<br><br>[15] == 1<br><br>Power Limit 1 is active                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| IA32_THERM_STATUS (0x19C)       | 00000000882A03CF<br><br>00000000882503CF<br><br>00000000882E03CF | [0]<br><br>  <br>  <br><br>[2]<br><br>  <br>  <br>  <br><br>[4]<br><br>  <br>  <br><br>[5]<br><br>  <br>  <br><br>[6]<br><br>  <br>  <br><br>[10]<br><br>  <br><br>[11]<br><br>  <br>  <br><br>[22:16]<br><br>  <br>  <br>  <br>  <br>  <br>  <br>  <br><br>[31] | [0] == 1<br><br>Currently Throttling (PROCHOT# or FORCEPR# tripped)<br><br>  <br><br>[2] == 1<br><br>PROCHOT# or FORCEPR# actively asserted<br><br>  <br><br>[4] == 0<br><br>CPU has not passed T<sub>junction</sub>, 90°C<br><br>  <br><br>[5] == 0<br><br>CPU has not passed Tjunction since boot<br><br>  <br>[6] == 1<br><br>Current temperature is over threshold<br><br>  <br>[10] == 0<br><br>Power is not being limited<br><br>  <br><br>[11] == 0<br><br>Power has not been limited since boot<br><br>  <br><br>[22:16] Core1 == 0x2A == 42<br><br>Core 1 is 42°C away from T<sub>junction</sub><br><br>  <br><br>[22:16] Core2 == 0x25 == 37<br><br>Core 2 is 37°C away from T<sub>junction</sub><br><br>  <br><br>[22:16] Core3&4 == 0x2E ==46<br><br>Core 3 & 4 are 46°C away from T<sub>junction</sub><br><br>  <br><br>[31] == 1<br><br>All readings are valid |
| IA32_PERF_CTL <br><br>(0x199)   | 00007C000000103B                                                 | [15:8]                                                                                                                                                                                                                                                           | [15:8] == 0x10 == 16<br><br>Target Multiplier is 16x                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| IA32_PERF_STATUS (0x198)        | 00007C000000062D<br><br>00007C000000103B                         | [15:8]                                                                                                                                                                                                                                                           | [15:8] Core 1&2&4 == 0x06 == 6<br><br>Core 1, Core 2, and Core 4’s Multiplier value is 6x (480MHz)<br><br>  <br><br>[15:8] Core 3 == 0x10 == 16<br><br>Core 3’s Multiplier value is 16x (1280MHz)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
<div align="center">Table 4C: Parsing of relevant MSR bitfields from Table 4B</div>

From the above information, the following conclusions can be made:
1. 80MHz is, indeed, the BCLK for this processor. This had been validated by cross-referencing values with other users who had the same processor in Hypothesis 1, but MSR 0xCD bits 3:0 help confirm this with empirical data from Intel’s official documentation.
2. MSR_PLATFORM_INFO returned 0x0000060002001400. Bits [15:8] explicitly define the Maximum Non-Turbo Ratio (0x14 = 20x). While bits [63:16] are categorized as reserved for the Airmont microarchitecture, byte 5 [47:40] contains 0x06, which directly mirrors the 6x minimum multiplier. This is interesting as the Goldmont microarchitecture (successor to Airmont) defines bits [47:40] as the LFM multiplier (low frequency mode), the highest performance per watt ratio. It’s noteworthy that the bits that hold the multiplier values for the highest performance per watt on the next generation of processors coincides with the multiplier the processor is enforcing while holding a low VCore value and throttling, though this doesn’t really prove anything for certain and is merely a noteworthy quirk.
3. The CPU has an active PL1 (sustained power limit) of 20W, which is plenty for a chip with a 6W TDP.
4. MSR 0x19C reveals that the system was undergoing throttling at the instant of observation, with PROCHOT# (or FORCEPR#) being actively pulled. FORCEPR# (Force Power Reduction) assertion is not suspect as both bit [10] (Power actively being limited) and bit [11] (Power limiting log) read 0. However, according to bits 4 and 5, the system had not crossed T<sub>junction</sub> (maximum allowed temperature on the processor die), and yet the processor was also over Thermal Threshold 1, despite the highest core temperature being 53°C (Core 2), which was completely normal, and at a 37°C gap from T<sub>junction</sub>. This contradiction between what the hardware is reporting and what the firmware believes points at a BD_PROCHOT, as this throttling must be due to external factors, since we have proved that internal PROCHOT has not been asserted (large delta from T<sub>junction</sub>.)
5. The OS was requesting a P-State with 16x multiplier, however, as seen in 0x198 [15:8], Cores 1, 2, and 4 were at 480MHz, but Core 3 was able to boost to 1280MHz. This proves nothing beyond what was already proved in Hypothesis 2: The processor seems to be able to clock above 480MHz, but only momentarily, and only while idle.

Hypothesis 3 was correct. Either a bug in the EC or a degraded physical component is triggering BD_PROCHOT, and thus asserting the PROCHOT# trip.

## Physical Fault Isolation:
Isolating and tracing PROCHOT# circuit to look for faults and determining whether the PROCHOT# trip is due to a failure in the circuit, actual BD_PROCHOT event, failed sensor, or an EC bug.

It is worth noting that BD_PROCHOT can be asserted for more than just overheating components on the board, as mentioned in the statement for Hypothesis 3. The common causes for a BD_PROCHOT assertion are:
1. Faulty/Non-Genuine Adapters: Not the case here, as a new Acer charger is being used to power this laptop.
2. Exceeding Power Limits: The Intel Pentium N3710 has a TDP of 6W, and as seen from 0x610 bits [14:0] and [15], the power limit is 20W and is being enforced. Furthermore, FORCEPR# is not being asserted, nor has been asserted since boot, as proved by bits [10] and [11].
3. Overheating Components: Disproved by 0x19C bits [4],[5], [22:16], and [31], yet being supported by bits [0],[2],[6], and [31].

Reason 3 directly contradicts itself. The PROCHOT# trip is being asserted, the temperature is over the thermal threshold, yet the processor’s die temperatures are staying relatively cool and at a large delta from T<sub>junction</sub>, as established in the conclusion of Hypothesis 4. To trace the PROCHOT# circuit, a schematic of the motherboard (Wistron Domino BA14285-1) and a boardview file is needed.

![](assets/Image%20FA.png)
<div align="center">Image FA: Annotated Schematic of processor I/O, detailing components relevant to PROCHOT#. R1860 is the primary suspect here, since abnormal behavior by R1860 (20kΩ pull up resistor responsible for keeping PROCHOT# at 1.8V) would result in a false positive PROCHOT# trip.</div>
![](assets/Image%20FB.png)
<div align="center">Image FB: Collated view of motherboard.</div>

By cross-referencing the physical silkscreen markings on the board with the motherboard’s CAD file in OpenBoardView, I located PROCHOT#’s pull-up circuit.

![](assets/Image%20FC.png)
<div align="center">Image FC: Left: OpenBoardView CAD layout of the PROCHOT# pull-up circuit Right: Annotated macro photo of corresponding SMD resistors and their resistances
</div>

As visible in Image FC, both R1860 and R1809, alongside other resistors in the surrounding area have been heavily oxidized and have undergone severe corrosion. Furthermore, R1809 is missing, and its pads are visibly blackened and crusty. This strongly implicates the pull-up circuit, R1860 in particular, in the assertion of PROCHOT#.

Also worth noting is the absence of R1809, which means that the EC is electrically disconnected from the PROCHOT#, meaning that it would have been unable to assert BD_PROCHOT even if there was a failure that required the EC to do so (sometimes, the components have their own MOSFETs that ground a trace that passes through the EC and goes through R1809).

While I do not have the experience or knowledge to accurately explain the observations made in Hypothesis 2’s investigation, I can make an educated guess. Refer to Appendix 1 for further information.

## Reflection:
While I have isolated the most probable fault, fixing it is a different problem. R1809 and R1860 are 0402 Surface Mount Devices (1.0mm × 0.5mm), and reworking them requires skill and equipment I don't have. This is work for professionals with the appropriate tooling, and foolishly trying to use regular cheap soldering equipment would very likely make the device into a paperweight.

# Exploring Repair Options:
Given the observations made above, it would be most sensible to get a technician to properly remove R1860 and R1809, clean the corroded pads, repair the trace (for R1809), and replace the resistors. However, this was unfeasible for me due to economical reasons.

## Option 1; Disabling TM1 and TM2:
The documentation for the N-series Intel® Pentium® Processors and Intel® Celeron® Processors implies that Thermal Monitor 1 and Thermal Monitor 2, the mechanisms responsible for throttling could be disabled, and doing so should theoretically disable the throttling mechanism used by the PROCHOT# trip.

![](assets/Image%20O1A.png)
<div align="center">Image O1A: Datasheet for N-series Intel® Pentium® Processors and Intel® Celeron® Processors, section 5.5.1: PROCHOT# states: “Assertion of the PROCHOT# input will trigger Thermal Monitor 1 or Thermal Monitor 2 throttling mechanisms if they are enabled”</div>

The Intel SDM Volume 4 documents MSR 0x1A0, otherwise known as “IA32_MISC_ENABLE”, whose 3rd bit is the “Automatic Thermal Control Circuit Enable (R/W)” bit, set to zero by default (on Airmont and Silvermont processors). However, upon retrieving its value (0x850089), it became apparent that the third bit was set to one, and therefore, TM1 and TM2 were enabled. It turns out that BIOS manufacturers often enable TM1 and TM2 by default.

Using the wrmsr command, I overwrote the third bit of MSR 0x1A0 to reflect 0 using the following command:

```bash
sudo wrmsr 0x1A0 0x850081
```

Reading MSR 0x1A0 now reflected “850081”, confirming that the changes had taken place. However, no change was observed in the throttling behavior exhibited by the CPU.

![](assets/Image%20O1B.png)
<div align="center">Image O1B: Intel SDM Vol 4’s documentation on MSR 0x1A0</div>

While the SDM did indeed mention that “in some products clearing this bit might be ignored in critical thermal conditions,” I had hoped that the assertion of BD_PROCHOT would not be considered a ‘critical thermal condition’. However, it makes sense why a PROCHOT# trip would be responded to with extreme precaution, as it is the literal mechanism responsible for ensuring the silicon doesn’t cook itself.

## Option 2; Overwriting NVRAM variables to disable BD_PROCHOT:
If disabling the processor’s throttling mechanism doesn’t work, we need to find a way to make the P-Unit disregard the external PROCHOT# trip entirely by trying to look for hidden vendor flags. However, there is no way to alter the P-unit’s code (aka PCU, a microcontroller on the CPU responsible for several low level functions, which includes the throttling we see) in a feasible manner to make it ignore the incoming PROCHOT# if no vendor bypass exists, as it is cryptographically signed.

The NVRAM (Non-Volatile Random Access Memory) holds the configuration used by the BIOS to set up the processor at boot (Refer Appendix 2 for more info). Dumping the BIOS and loading it into a program called [UEFITool](https://github.com/longsoft/uefitool), and searching for the keyword “PROCHOT” yields several results, mainly within setuputility/PE32 Image section.

![](assets/Image%20O2A.png)
<div align="center">Image O2A: Screenshot of UEFITool displaying search results of “PROCHOT” in the dumped BIOS file</div>

Extracting the PE32 Image Section, we get a .efi file, a compiled UEFI binary from which IFR’s (Internal Form Representation) can be extracted. This describes the menus, options, strings, and settings that are displayed in a BIOS menu. However, it is worth noting that the IFR does not hold the current values for anything, rather, the BIOS loads the text and placeholder material from an IFR, whereas the NVRAM holds the default and current settings.

[IFRExtractor](https://github.com/LongSoft/IFRExtractor-RS), a tool used for extracting the IFR from UEFI Binaries created nine text files from the extracted PE32 Image Section. Each holding a different page (Such as ‘thermals’, ‘power’, or even just language variants). Of the nine files, two mentioned the word “PROCHOT”; “Advanced”, and “Power”, both of which were never visible when accessing the BIOS.

![](assets/Image%20O2B.png)
<div align="center">Image O2B: Extracted IFR for the “Power” page, reflecting 3 results for “PROCHOT”</div>

‘OneOf Prompt: “Bi-Directional PROCHOT#” reflects a selection menu, had Acer not disabled this page. The ‘Help’ section is a description of the feature, and it reads “When a processor thermal sensor trips(either core),the PROCHOT# will be driven.If bi-directional is enable ,external agents can drive PROCHOT# to throttle.” This is precisely the feature we need, and ‘VarStoreId’ and ‘VarOffset’ reflect the data structure where the setting is held and the offset at which the setting is stored (0x101). Here, the offset is at byte index 257, the 258th byte, and ‘size’ reflects that the corresponding variable is 8 bits (1 byte) in size.

In theory, rewriting the NVRAM, which is where the BIOS settings are saved, to reflect 0x0 at address 0x101 in data structure 0x1234, or the Setup region, should theoretically disable the ‘Bi-directional’ aspect of BD_PROCHOT.

However, booting into a UEFI shell and attempting to write to NVRAM variables at VarOffset 0x101 within VarStoreId 0x1234 (found in the Power - - - > Advanced CPU Control menu) resulted in a “WRITE_PROTECTED” error, despite the BIOS SPI region lock (VarOffset 0x208) being disabled, (NVRAM variables often live in the BIOS region of the SPI flash chip on modern systems).

When the UEFI shell tries to write to NVRAM by calling the SetVariable() function, it calls the VariableSmmRuntimeDxe driver, which forwards the request to the VariableSmm UEFI driver, which helps interact securely with NVRAM variables by ensuring no unauthorized changes are made to NVRAM (see Appendix 2 for more info), and  is likely blocking our write request.

![](assets/Image%20O2C.jpeg)
<div align="center">Image O2C: UEFI Shell reflecting error writing to VarOffset 0x101 and 0x208 reflecting 0.</div>

The only way to write to NVRAM while VariableSmm is actively preventing it is to flash the SPI chip externally while the system is powered off. However, if this is the route to be taken, I’d rather flash an unlocked image of the BIOS that exposes all the hidden settings available in the BIOS menu.

## Option 3; Manipulating Multiplexer mechanics to ‘spoof’ a logic 1 to the P-Unit:
It’s apparent that the firmware is designed to prevent any unauthorized writes to it, which meant that while we were able to find a hidden vendor flag to make the P-Unit disregard incoming BD_PROCHOT signals, we were unable to alter it.

What if, instead of changing the P-Unit’s behavior, we tried to ‘spoof’ a signal to the P-Unit? Perhaps injecting 1.8V on the end of R1860 that’s connected to AD50 would work, but that necessitates a bench supply, and is just a physical process that introduces a lot of risk that isn’t particularly necessary.

#### Part 1: Linux
To claim an unclaimed GPIO pin via sysfs, the global GPIO number needs to be written to the virtual GPIO export file (/sys/class/gpio/export), after which the kernel performs the necessary operations to claim, initialize, and lock the pin. After this, configurations can be written to virtual files to alter the GPIO pin’s behavior.

A processor has many pins, but so many more functions. Hence, for most circuits, a multiplexer sits between the internal circuitry and the CPU’s BGA. Indeed, PROCHOT_B is one such ball (usually, only power and pins that deal with high bandwidth data are exempt from having a multiplexer), and as seen in the linux kernel’s GPIO Controller source code for the cherryview and brasswell architectures, PROCHOT_B (“PROCHOT_N” according to the ‘N-series Intel® Pentium® Processors and Intel® Celeron® Processors Datasheet – Volume 2’), it has a community ID of 32. (Intel GPIO Controllers divide pins into ‘communities’, each with their own base ID.)

![](assets/Image%20O3A.png)
<div align="center">Image O3A: Intel’s pinctrl-cherryview driver for GPIO control of Cherryview/Braswell SoCs. Note that PROCHOT_B is pin 32 (line 311) in the north community (line 284).</div>

To find the Base ID for the community for PROCHOT_B, the following commands were run:

```bash
sudo mount -t debugfs none /sys/kernel/debug
```
<div align="center">(Mounting the debugfs filesystem)</div>
and

```bash
sudo grep -E "INT33FF|cherryview" /proc/iomem
```
<div align="center">(Lists all detected Intel Cherryview/Braswell GPIO hardware controllers in its memory map)</div>

which returns:
```
fed80000-fed87fff : INT33FF:00
  fed80000-fed87fff : INT33FF:00 INT33FF:00
fed88000-fed8ffff : INT33FF:01
  fed88000-fed8ffff : INT33FF:01 INT33FF:01
fed90000-fed97fff : INT33FF:02
  fed90000-fed97fff : INT33FF:02 INT33FF:02
fed98000-fed9ffff : INT33FF:03
  fed98000-fed9ffff : INT33FF:03 INT33FF:03
```
<div align="center">All detected Cherryview/Brasswell GPIO hardware controllers & their memory mappings (note that INT33FF:01's Base address is FED88000)</div>

Finally, to look for which GPIO pin is wired to the CPU's thermal throttling signal and to reflect its current state:
```bash
sudo grep -rn "PROCHOT" /sys/kernel/debug/pinctrl/ /sys/kernel/debug/gpio 2>/dev/null
```
Which returns:
```
/sys/kernel/debug/pinctrl/INT33FF:01/pinconf-pins:27:pin 32 (PROCHOT_B): input bias disabled, output drive push pull
/sys/kernel/debug/pinctrl/INT33FF:01/pinmux-pins:27:pin 32 (PROCHOT_B): (MUX UNCLAIMED) INT33FF:01:642
/sys/kernel/debug/pinctrl/INT33FF:01/pins:26:pin 32 (PROCHOT_B) 32:INT33FF:01 GPIO 0x00010300 0x05c00060
```

INT33FF:01 has been identified to be the specific community corresponding to PROCHOT_B, and it has a base ID of 610 (see Appendix 3). The global GPIO number for PROCHOT_B is 642 (Base ID + Community ID). Now, to claim PROCHOT_B to be utilized as a GPIO pin for userspace, we simply write it to the export file:

```bash
echo 642 | sudo tee /sys/class/gpio/export && echo in | sudo tee
/sys/class/gpio/gpio642/direction
```

The first command claims PROCHOT_B for userspace usage; the second sets it to high impedance (Hi-Z). Here, PROCHOT_B offers resistances measuring in MΩ, which encourages ‘floating’ behavior, so it may randomly collect potential difference. However, it is safer than the alternative of grounding it (puts unnecessary strain on the corroded R1860 resistor, which may still have some amounts of continuity between its ends) or pushing 1.8V into it (would cause bus contention if R1809 was in place and the EC asserted a PROCHOT# event).

#### Part 2: Windows
Windows doesn’t allow running unsigned drivers without enabling Test Signing Mode, which is a rabbit hole best avoided. Luckily, we don’t require a driver to apply this fix in a volatile manner. Using the sysfs GPIO Interface as shown above isn’t actually necessary- it’s a choice made for convenience as it simply abstracts away the ugly register mechanics otherwise needed to reconfigure PADCTRL0 (Pin mode, direction, electrical termination, and I/O data state) and PADCTRL1 (Interrupt triggering, signal inversion, electrical output type, and lock). These are, in fact, the exact same mechanics used in Hypothesis 4 to extract information from MSR values.

![](assets/Image%20O3B.png)
<div align="center">Image O3B: RWEverything, Task Manager, and CPU-Z prior to the MMIO configuration fix</div>

0xFED8CC10 corresponds to PADCTRL0, and 0xFED8CC14 to PADCTRL1 (see Appendix 4). Comparing before and after values of these registers from linux when we use the sysfs workaround, we get the following table:

|                |                     |                     |
| -------------- | ------------------- | ------------------- |
|                | PADCTRL0 (FED8CC10) | PADCTRL1 (FED8CC14) |
| Previous Value | 0x00010300          | 0x05c00060          |
| New Value      | 0x00018300          | 0x05c00000          |
<div align="center">Table O3A: PADCTRL0-PADCTRL1 information and configuration</div>

From the values in Table O3A, we can use RWEverything to edit addresses FED8CC14 and FED8CC10 (in that order, first ensuring that PADCTRL1 is configured to ensure that RX/TX signal inversion is disabled, as a safety precaution).

![](assets/Image%20O3C.png)
<div align="center">As seen above, editing FED8CC14 and FED8CC10 to match the values observed in antiX after the sysfs workaround has brought about the exact same behavior in Windows- i.e, the system is running at its proper clock speeds, as shown by both CPU-Z and Task Manager.</div>

#### Part 3: Quantifying and Recording jump in performance
(NOTE: These measurements have been taken on antiX linux)

![](assets/Graph%20O3A.png)
<div align="center">Graph O3A: Frequency-Sample graph under load (Default Governor)</div>

Graph O3A shows the new frequencies under the exact same testing conditions as Graph 2B. Once again, a part of the graph shows apparently random values, but this again can be attributed to the 5 minute stress test ending before the logger, and even the ‘random’ values appear to be far above the 0.48GHz floor previously observed. Furthermore, under load, all cores appear to be locked to 2.56GHz, showing that the processor can now run at full speeds.

## Appendix 1:
When Idle, the CPU cores enter deep-idle C states, where its internal clock is essentially ‘turned off’, a process called gating. When an interrupt briefly requires the core to do work, the ‘sleeping’ core is ‘turned on’ and resumes normal function.

When we poll a deep-idle core, it is possible that the kernel reports the last requested target frequency while the core is asleep. It wasn’t an intermittent assertion of BD_PROCHOT, but rather a kernel telemetry artifact where scaling_cur_freq returns the last P-state request in IA32_PERF_CTL rather than actual clock-gated core frequency during C-state residency.

In a healthy system, this software fallback goes unnoticed because the moment the core is active, it instantly shoots up to meet that requested target frequency; here, however, it gives us values that imply that the CPU performs healthily when idle.

When all 4 cores are locked in C0 (100% active state), the system reports actual frequencies, which reflect severe throttling, as seen in Graphs 2B and 2C.
- **It should be noted that this is an educated guess given the information obtained and certainly not a decisive conclusion.**

## Appendix 2:
- When an x86_64 device’s CPU cores power up, they’re in an unconfigured state. The CPU is hardcoded to point to the reset vector (often 0xFFFFFFF0), and begins loading the IBB (Initial Boot Block), which contains BIOS code.
- Altering NVRAM variables would help because the processor uses BIOS code to set itself up when powering up, and would be able to alter registers that aren’t exposed to the user that could disable BD_PROCHOT’s Bi-directional aspect.
- The BIOS stored on the SPI flash chip follows a strict initialization sequence. To understand why Repair Option #2 failed, the following steps of the UEFI Platform Initialization sequence must be understood:
	- NOTE: The following breakdown distills the UEFI PI sequence to the memory mapping, driver loading, and security boundaries relevant to our write-protection roadblock so as to not overcomplicate the appendix with the several granular sub-phases and model specific quirks in this process.
	- SEC (Security) Phase:
		- Sets up CAR (Cache-as-RAM) as system RAM is uninitialized
		- Establishes Hardware Root of Trust
	- PEI (Pre-EFI-Initialization) Phase:
		- Wakes up the CPU, chipset and other components
		- Memory Training
		- Allocates SMRAM (System Management RAM), an isolated region of DRAM reserved for the CPU for when it’s in SMM.
	- DXE (Driver Execution Environment) Phase:
		- This is the phase where the entire system gets ‘connected’ and properly communicates
		- GOP (Graphics Output Protocol) is loaded
		- VariableSmm and VariableSmmRuntimeDxe are initialised here. The former is the ‘back-end’ SMI (System Management Interrupt, responsible for raising the CPU into System Management Mode, where regular execution is frozen so that the CPU can handle critical tasks). However, it is not accessible to the regular OS; VariableSmmRuntimeDxe is the ‘front-end’ through which the OS requests writes to write-protected regions of the SPI Flash, and the VariableSmmRuntimeDxe driver then calls a function that passes data to the VariableSmm driver, which verifies the legitimacy of the write and either rejects or allows the write.
		- CPU reads setup configuration data from NVRAM data structures and becomes ready for full fledged execution.
		- In the last few steps of the DXE phase, the entire BIOS space (including NVRAM variables) is locked using either the BCRs (BIOS Control Registers) or SMM-Protected Range Registers. Write operations after this point will need approval from the VariableSmm driver.
	- BDS (Boot Device Selection) Phase:
		- GOP (Graphics Output Protocol) is used to wake up the GPU and initialize the display.
		- This is the phase where the F2 BIOS menu is made accessible, alongside other features like the F12 Boot Menu (keys vary depending on vendor).
		- Reads NVRAM to obtain boot priority, security enforcements, etc.
		- Device Discovery (looks for bootable devices)
		- Executes the loader (bootmgfw.efi or grubx64.efi)

### Appendix 3:
- AD50 is the alphanumeric coordinate on the CPU’s BGA which refers to the physical CPU contact through which PROCHOT\_B is connected to the PROCHOT#\_CPU trace on the motherboard via the multiplexer.
- PROCHOT_B is part of the CPU’s internal circuitry and sits on the other side of AD50 through the multiplexer. Thus, shifting the multiplexer from AD50 (Native Mode) to GPIO Mode via sysfs unlatched the processor as it cut the incoming signal that would otherwise result in a PROCHOT# trip.
- INT33FF is the ACPI Hardware ID (HID) used by the Advanced Configuration and Power Interface standard to identify hardware connected to a motherboard. Intel CPU’s often group pins into ‘communities’ such as southwest, north, east, and southeast.
- Terminal Logs and Commands Executed to obtain GPIO Controller information:

```
$ sudo cat /sys/kernel/debug/gpio
gpiochip0: GPIOs 512-609, parent: platform/INT33FF:00, INT33FF:00:

gpiochip1: GPIOs 610-682, parent: platform/INT33FF:01, INT33FF:01:

gpiochip2: GPIOs 683-709, parent: platform/INT33FF:02, INT33FF:02:

gpiochip3: GPIOs 710-795, parent: platform/INT33FF:03, INT33FF:03:

gpiochip4: GPIOs 796-798, parent: platform/INT0002:00, INT0002 Virtual GPIO:
 gpio-798 (                    |ACPI:Event          ) in  lo IRQ
```

It is visible that INT33FF:01’s first pin is 610; thus, INT33FF:01’s base ID is 610. As we know from Image O3A, INT33FF:01 corresponds to the North Community GPIO controller on the CPU.

Using the sysfs GPIO interface was a choice made purely for convenience. AntiX ships with it enabled (unlike other modern distros which chose to disable it in favor of the modern /dev/gpiochipN interface), and the sysfs GPIO interface doesn’t require an owner, thus, I wouldn’t need to have a background process for maintaining the fix, unlike the /dev/gpiochipN interface.

```bash
$ sudo grep -rn "PROCHOT" /sys/kernel/debug/pinctrl/ /sys/kernel/debug/gpio 2>/dev/null
/sys/kernel/debug/pinctrl/INT33FF:01/pinconf-pins:27:pin 32 (PROCHOT_B): input bias disabled, output drive push pull
/sys/kernel/debug/pinctrl/INT33FF:01/pinmux-pins:27:pin 32 (PROCHOT_B): (MUX UNCLAIMED) INT33FF:01:642
/sys/kernel/debug/pinctrl/INT33FF:01/pins:26:pin 32 (PROCHOT_B) 32:INT33FF:01 GPIO 0x00018300 0x05c00000
```

### Appendix 4:

![](assets/Image%20A4A.png)
<div align="center">Image A4A: pinctrl-cherryview.c macro definitions</div>

As seen in the above image, pintrl-cherryview.c defines several macros. For us, the relevant ones are:

| CHV_PADCTRL0           | 0x000 [relative to family base address] |
| ---------------------- | --------------------------------------- |
| FAMILY_PAD_REGS_OFF    | 0x4400                                  |
| FAMILY_PAD_REGS_SIZE   | 0x400                                   |
| MAX_FAMILY_PAD_GPIO_NO | 15                                      |
| GPIO_REGS_SIZE         | 8                                       |
<div align="center">Table A4A: Relevant macros from Image A4A</div>

We know that the base address for INT33FF:01 is 0xFED88000, and from the macros, we know that each community is divided into ‘families’ of 15 members. With some basic arithmetic, we know that:

- PROCHOT_B is located in family 2:
	- Family Number = int((Community Pin Number)/15) = 2
- PROCHOT_B is pin number 2 in family 2:
	- Pin number = ((Community Pin Number)%(15)) = 2
- Table offset = 0x4400 (given)
- Family offset = 0x400 (given)
- Register offset = 0x8 (given)

To calculate the address of PADCTRL0, we use the formula:
```
Address (PADCTRL0) = 0xFED88000 + 0x4400 + (2*(0x400)) + (2*(0x8))
```
Thus, Address(PADCTRL0) = 0xFED8CC10

![](assets/Image%20A4B.png)
<div align="center">Image A4B: pinctrl-cherryview.c line 60 showing PADCTRL1 at relative offset 0x04</div>

| CHV_PADCTRL1 | 0x004   [relative to family base address] |
| ------------ | ----------------------------------------- |
<div align="center">Table A4B: Relevant macros from Image A4B</div>

As seen above, PADCTRL1 is at a relative offset of 0x004 to PADCTRL0. 

Thus, Address(PADCTRL1) = 0xFED8CC14
