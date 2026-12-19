# DMN16HighVolumeDataValidationBenchmark

## 1. Purpose

End-to-end smoke benchmark over a DMN 1.6 model (87 decisions: literal expressions, boxed expressions, decision tables, BKMs, a decision service, date/time, list, string and number built-ins) evaluated over wide input rows.
It answers "did the engine allocate more or run slower overall?". It does not explain why; use focused benchmarks for that.

- Primary metric: `gc.alloc.rate.norm` (bytes per operation). Always run with `-prof gc`.
- Wall time is noisy (JIT outcome differs per fork, machine state). Treat it as informational unless the environment is controlled.

## 2. Parameters and benchmarks

| Name | Description |
| :--- | :--- |
| `evaluateSingleRow` | One `evaluateAll` of a fixed row (index 42). |
| `evaluateBatchRows` | `evaluateAll` over 250 prebuilt rows. `@OperationsPerInvocation(250)` makes time and allocation per row, comparable with `evaluateSingleRow`. |
| `extraTopLevelInputs` (`0`, `100`) | Extra unreferenced top-level input variables added to every row. |

Defaults: average time in microseconds, `@Fork(10)`, 5 warmup and 5 measurement iterations of 3 s.

`evaluateSingleRow` always takes the same path through the decision tables. `evaluateBatchRows` varies tier and country per row and reaches every rule of the 40-rule table, so use it when the change under test affects table evaluation. For the decisions and DMN 1.6 features the model covers, see section 4 of [`../README.md`](../README.md).

## 3. Build and run

Prerequisites: JDK 17 or newer (the build targets Java 17), Maven, and the Drools/KIE artifacts of version `version.org.drools` (default `999-SNAPSHOT`, defined in `drools-benchmarks-parent/pom.xml`) in your local Maven repository or a reachable repository. Pass `-Dversion.org.drools=<version>` to Maven to benchmark another version.

Run from `drools-benchmarks-parent`. The command below runs `evaluateSingleRow` and `evaluateBatchRows` for `extraTopLevelInputs=100`: 2 benchmarks x 10 forks x 30 s of warmup and measurement, so allow at least 10 minutes plus JVM startup and setup. Without `-p` the class runs both parameter values, about twice as long.

```bash
mvn clean package -DskipTests -pl drools-benchmarks -am
java -jar drools-benchmarks/target/drools-benchmarks.jar \
  -prof gc -p extraTopLevelInputs=100 DMN16HighVolumeDataValidationBenchmark
```

**JVM arguments.** `@Fork` sets `jvmArgsAppend` (heap, GC, `-Dlogback.configurationFile=logback-dmn-smoke.xml`, which sets `org.kie`, `org.drools` and root to ERROR).

- No CLI flag: the annotation arguments are used.
- `-jvmArgs "<flags>"`: your flags are placed before the annotation arguments, which are kept. For a repeated flag the JVM uses the last one, the annotation's, so `-jvmArgs` cannot override them. Edit the annotation to change them.
- `-jvmArgsAppend "<flags>"`: replaces the annotation arguments; heap, GC and logging config are lost.
- Check the `# VM options` header of every fork, and the effective logger levels printed by setup.

**Setup validation (fails fast).** Setup throws if a row produces any DMN message, a decision result is null, a golden value of row 42 differs, or `evaluateAll` mutates the input context.
`-jvmArgs "-Ddmn.bench.skipRowValidation=true"` skips only the message check of the 250 batch rows. It is experiment-only; validation stays on by default, and results you compare or publish must not use it.

**Standalone check.** `main()` runs the full setup and 1,000 evaluations without JMH (not a measurement):

```bash
java -Dlogback.configurationFile=logback-dmn-smoke.xml \
  -cp drools-benchmarks/target/drools-benchmarks.jar \
  org.drools.benchmarks.dmn.runtime.DMN16HighVolumeDataValidationBenchmark
```

## 4. Comparing two builds (A vs B)

1. **Freeze each side.** Build each side separately (`mvn clean package`, which also generates `target/classes/META-INF/BenchmarkList`, required by the JMH launcher), then copy the classes and all jars into its own directory and record checksums. Replace the engine jars with the build under test. Never run from a shared local Maven repository that another build can overwrite. The commands below are for Linux and macOS; see section 5 for Windows.
   ```bash
   mvn -q dependency:build-classpath -Dmdep.outputFile=cp.txt -pl drools-benchmarks   # add -Dversion.org.drools=<version> if needed
   mkdir -p A/lib && cp -R drools-benchmarks/target/classes A/classes
   tr ':' '\n' < cp.txt | xargs -I{} cp {} A/lib/        # then put side A's engine jars in A/lib
   (cd A/lib && shasum -a 256 *.jar > ../jars.sha256)    # sha256sum on most Linux distributions
   diff A/jars.sha256 B/jars.sha256                      # only the expected jars may differ
   ```
2. **Keep everything else identical:** benchmark classes, logback config, JDK, VM options, parameters.
3. **Interleave one fork per process, at least 10 rounds.** A2 is a second copy of A, the same-session A/A control. The order rotates each round so no side is always last. With the defaults this is 30 forks of 30 s measured time plus setup and startup, so allow at least 15 minutes plus JVM startup and setup:
   ```bash
   sides=(A A2 B)
   for i in $(seq 1 10); do
     for k in 0 1 2; do
       side=${sides[$(( (i + k) % 3 ))]}   # rotate the order each round
       d=${side%2}                         # A2 runs the classes and jars of A
       java -cp "$d/classes:$d/lib/*" org.openjdk.jmh.Main \
         DMN16HighVolumeDataValidationBenchmark.evaluateSingleRow \
         -p extraTopLevelInputs=100 -f 1 -prof gc \
         -rf json -rff "res_${side}_$i.json" > "log_${side}_$i.log" 2>&1
     done
   done
   grep -h "^# VM options" log_*.log | sort | uniq -c   # expect one distinct line
   ```
4. **Decide on allocation.** Per round, compute the ratio of B (and A2) to A for `gc.alloc.rate.norm`, then the median and a bootstrap interval over rounds (Python 3):
   ```python
   import json, random, statistics as st
   def alloc(side, i):  # mean over the fork's measurement iterations
       v = json.load(open(f"res_{side}_{i}.json"))[0]["secondaryMetrics"]["gc.alloc.rate.norm"]["rawData"][0]
       return sum(v) / len(v)
   for side in ("A2", "B"):
       r = [alloc(side, i) / alloc("A", i) - 1 for i in range(1, 11)]
       b = sorted(st.median(random.choices(r, k=len(r))) for _ in range(5000))
       print(side, f"median {st.median(r):+.3%} 95% [{b[125]:+.3%}, {b[4874]:+.3%}]", sum(x < 0 for x in r), "of", len(r), "rounds negative")
   ```
   The A2 interval is the noise floor. A change is real only if B's interval is clear of it and the sign is consistent across rounds.
5. **Time (informational).** Use the same code with `["primaryMetric"]["rawData"][0]`. Report the share of forks in the fast and slow groups and each group's median. Ignore a time result if the A2 control already shows a large spread.

## 5. Running on different operating systems

### Linux
- Classpath separator `:`. Pin cores: `taskset -c 2,3 java -cp "A/classes:A/lib/*" org.openjdk.jmh.Main ...`
- For time-sensitive runs: performance governor (`cpupower frequency-set -g performance`), turbo boost off, SMT off (or leave sibling cores idle), AC power, otherwise idle machine.
- If `perf` is installed, `-prof perfnorm` reports instructions and cycles per operation; check `-lprof` for availability.

### macOS
- Classpath separator `:`. No core pinning or fixed frequency; `taskpolicy -b` throttles instead of pinning, so do not use it.
- Use `caffeinate -i java ...`, AC power and an idle machine. Trust allocation; treat time as informational.

### Windows
- **Not verified on Windows.** The commands in this section were written from documentation and have not been run. Check them once before relying on them; the likeliest problems are quoting of the classpath wildcard with `start /affinity` and `*>` redirection of native commands in PowerShell. Report any fix.
- Classpath separator `;`. Set the High performance power plan (`powercfg /setactive SCHEME_MIN`) and use an idle machine.
- Pin with `start /wait /b /affinity 0xC java -cp "A\classes;A\lib\*" org.openjdk.jmh.Main ...`
- PowerShell freeze step (replaces the `tr`/`xargs`/`shasum`/`diff` lines of section 4, step 1; `cp.txt` uses `;` on Windows):
  ```powershell
  mkdir A\lib; Copy-Item -Recurse drools-benchmarks\target\classes A\classes
  (Get-Content cp.txt) -split ';' | ForEach-Object { Copy-Item $_ A\lib\ }   # then put side A's engine jars in A\lib
  Get-FileHash A\lib\*.jar | ForEach-Object { "$($_.Hash.ToLower())  $(Split-Path $_.Path -Leaf)" } | Set-Content A\jars.sha256
  Compare-Object (Get-Content A\jars.sha256) (Get-Content B\jars.sha256)    # only the expected jars may differ
  ```
- PowerShell loop:
  ```powershell
  $sides = 'A','A2','B'
  foreach ($i in 1..10) { foreach ($k in 0..2) {
    $s = $sides[($i + $k) % 3]
    $d = $s -replace '2$',''
    java -cp "$d\classes;$d\lib\*" org.openjdk.jmh.Main DMN16HighVolumeDataValidationBenchmark.evaluateSingleRow `
      -p extraTopLevelInputs=100 -f 1 -prof gc -rf json -rff "res_${s}_$i.json" *> "log_${s}_$i.log"
  } }
  ```

### Containers, VMs and shared CI runners
Fine for allocation. Unsuitable for reliable time: no core pinning or hardware counters, and noisy neighbours.

## 6. Interpreting results

- Allocation is the gate; time is secondary.
- Always run an A/A control (A2) in the same session and derive the threshold from it. Do not reuse a number from another session.
- Thresholds are specific to the JDK, CPU architecture and input width; re-derive them when any of these changes.
- A single odd fork is possible; judge by the median across forks, not the worst fork.
- If the golden snapshot (`GOLDEN_ROW_42` in the class) fails after an intentional change, update it deliberately.
