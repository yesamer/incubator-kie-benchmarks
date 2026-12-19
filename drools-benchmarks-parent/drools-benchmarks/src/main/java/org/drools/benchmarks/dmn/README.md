# Apache KIE DMN & FEEL Engine Benchmarking Guide

This guide explains how to build, run, profile, and create benchmarks for the Apache KIE **DMN (Decision Model and Notation)** and **FEEL (Friendly Enough Expression Language)** execution and compilation engine.

---

## 1. DMN Benchmark Structure

DMN benchmarks are located under `org.drools.benchmarks.dmn.*` and categorized by engine subsystem:

| Package | Purpose & Focus Area | Key Benchmark Classes |
| :--- | :--- | :--- |
| `org.drools.benchmarks.dmn.runtime` | High-volume & transactional DMN decision model evaluation | `DMN16HighVolumeDataValidationBenchmark`<br>`DMNEvaluateDecisionTableBenchmark`<br>`DMNEvaluateDecisionBenchmark`<br>`DMNEvaluateContextBenchmark`<br>`DMNEvaluateBKModelBenchmark` |
| `org.drools.benchmarks.dmn.feel` | Microbenchmarks for FEEL expressions, functions, and runtime context | `EvaluationContextImplBenchmark`<br>`FEELConditionAndLoopBenchmark`<br>`FEELListFilteringBenchmark`<br>`feel.functions.*`, `feel.datetime.*` |
| `org.drools.benchmarks.dmn.buildtime` | DMN XML parsing, semantic validation, and `DMNRuntime` compilation | `DMNBuildComplexDMNModelBenchmark`<br>`DMNBuildDecisionTableBenchmark`<br>`DMNBuildKJarBenchmark` |
| `org.drools.benchmarks.dmn.example` | End-to-end industry standard DMN models | `DMNCH11ExampleBenchmark` (DMN Spec Chapter 11 Loan Approval) |
| `org.drools.benchmarks.dmn.codegen` | Pre-compiled / executable model code generation | `PrequalificationCodegenBenchmark`<br>`ImportedModelCodegenBenchmark` |
| `org.drools.benchmarks.dmn.efesto` | Efesto compilation and runtime integration | `DMNCompilationDecisionBenchmark`<br>`DMNEvaluateDecisionBenchmark` |

DMN XML models are stored in:
`drools-benchmarks-parent/drools-benchmarks/src/main/resources/dmn/`

---

## 2. Building the Benchmark Suite

From the repository root or `drools-benchmarks-parent/drools-benchmarks`:

```bash
mvn clean install -DskipTests
```

This compiles the benchmarks, runs JMH annotation processing, and outputs the executable JAR:
`drools-benchmarks-parent/drools-benchmarks/target/drools-benchmarks.jar`

---

## 3. Running DMN Benchmarks

### 3.1. High-Volume DMN 1.6 Data Validation Benchmark
Measures high-volume data validation (87 decisions over wide enterprise records). This is the single reference model for DMN engine measurements: 50 FEEL literal / decision-table rules, 10 DMN 1.6 boxed-expression decisions, and 27 decisions covering date/time/duration, ranges, list/number/string/context built-ins, relation, boxed list and function, a decision service, a BKM chain and four more decision tables (UNIQUE with 40 rules, COLLECT, PRIORITY, RULE ORDER). See section 4 for the DMN 1.6 features it covers.
The `extraTopLevelInputs` parameter (`0` or `100`) adds that many unreferenced top-level input variables per row, to reproduce wide, partly unused payloads.

This benchmark is a smoke / end-to-end check to track performance and allocation changes between versions. Gate on `gc.alloc.rate.norm` (`-prof gc`); wall time is informational. Build and run commands, A/B comparison procedure, per-OS notes and result interpretation are in [`runtime/README.md`](runtime/README.md).

### 3.2. Multi-Threaded Concurrency Testing
Evaluate lock contention and GC allocation pressure under concurrent worker threads. Setup validates the result and the input context only single-threaded, and all threads share one prebuilt context, so concurrent results are not checked by the golden validation. Do not use this mode for the smoke comparison of `runtime/README.md`:

```bash
# 4 concurrent worker threads
java -jar drools-benchmarks-parent/drools-benchmarks/target/drools-benchmarks.jar \
  -t 4 \
  org.drools.benchmarks.dmn.runtime.DMN16HighVolumeDataValidationBenchmark
```

### 3.3. Running All DMN Runtime or FEEL Benchmarks
You can use wildcards to run entire packages and export results. These runs are long: every benchmark class and `@Param` combination is run with its own forks, warmup and measurement iterations.

```bash
# Run all DMN runtime benchmarks and export results to CSV
java -jar drools-benchmarks-parent/drools-benchmarks/target/drools-benchmarks.jar \
  -foe true -rf csv -rff dmn-runtime-results.csv \
  "org.drools.benchmarks.dmn.runtime.*"

# Run all FEEL function microbenchmarks (-jvmArgs is safe here: the classes in the feel.functions package have no @Fork jvmArgsAppend)
java -jar drools-benchmarks-parent/drools-benchmarks/target/drools-benchmarks.jar \
  -jvmArgs "-Xms4g -Xmx4g" \
  -f 1 -wi 3 -i 5 \
  "org.drools.benchmarks.dmn.feel.functions.*"
```

---

## 4. Reference Model Coverage
The model has 87 decisions, 6 inputs (`Customer`, `Transactions`, `Tags`, `Scores`, `Metadata`, `Account`) and 4 BKMs. Rows contain dates, times and durations, and the customer tier and country vary by row so that all 40 rules of the large decision table are hit.

| DMN 1.6 area | Decisions |
| :--- | :--- |
| Literal expressions | `Val_01` to `Val_50` and entries inside the boxed expressions |
| Boxed context (incl. nested) | `Val_51`, `Val_60`, `Val_71` to `Val_74`, body of `ComputeRiskBreakdown` |
| Boxed conditional / filter / `for` / `some` / `every` | `Val_52` / `Val_53` / `Val_54` / `Val_56` / `Val_55` |
| Boxed invocation, BKM chain | `Val_57` to `Val_59`, `Val_82` (`AdjustedScore` calls `ComputeFinancialScore`) |
| Relation, boxed list, boxed function | `Val_76` and `Val_77`, `Val_78`, `Val_79` and `Val_80` |
| Decision service | `ScoringService`, invoked by `Val_81` |
| Decision tables | FIRST (`Val_46`, 4 rules), UNIQUE (`Val_84`, 40 rules x 4 inputs), COLLECT with SUM (`Val_85`, 12 rules), PRIORITY (`Val_86`, 8 rules), RULE ORDER (`Val_87`, 6 rules) |
| Type constraints | `allowedValues` on `tRiskGrade` (result type of `Val_83`) |
| Date, time, durations | `Val_61` to `Val_67`, `Val_74` |
| Ranges, `instance of` | `Val_68`, `Val_69`, `Val_70` |
| List, number, string, context, conversion functions | `Val_71` to `Val_75` |

Not covered: imports, `now()` / `today()` (not repeatable), and some rarely used built-ins and range functions (`list replace`, `round half down`, `log`, `exp`, `odd`, `is`, `day of year`, `month of year`, `week of year`, `met by`, `overlaps before`, `overlaps after`, `finishes`, `finished by`, `starts`, `started by`).

---

## 5. Profiling & Diagnostics

### 5.1. GC Allocation Profiling (`-prof gc`)
Inspect memory churn (bytes allocated per operation and allocation rate in MB/s). Restricting to one parameter value keeps the run shorter; without `-p` the class runs both values and takes at least 20 minutes:

```bash
java -jar drools-benchmarks-parent/drools-benchmarks/target/drools-benchmarks.jar \
  -prof gc -p extraTopLevelInputs=100 \
  org.drools.benchmarks.dmn.runtime.DMN16HighVolumeDataValidationBenchmark
```

### 5.2. CPU & Allocation Flamegraphs (`-prof async`)
Generate interactive HTML flamegraphs to detect engine hot spots. This needs [async-profiler](https://github.com/async-profiler/async-profiler) installed; point `libPath` at its native library (`libasyncProfiler.so` on Linux, `libasyncProfiler.dylib` on macOS). Quote the profiler argument, because `;` is a shell separator:

```bash
# CPU Flamegraph
java -jar drools-benchmarks-parent/drools-benchmarks/target/drools-benchmarks.jar \
  -prof "async:libPath=/path/to/libasyncProfiler.so;output=flamegraph;dir=./flamegraphs" \
  -f 1 -wi 3 -i 5 \
  org.drools.benchmarks.dmn.runtime.DMN16HighVolumeDataValidationBenchmark
```

---

## 6. Writing a New DMN Benchmark

Follow this template when adding new DMN benchmarks:

```java
package org.drools.benchmarks.dmn.runtime;

import java.io.IOException;
import java.util.concurrent.TimeUnit;
import org.drools.benchmarks.dmn.util.DMNUtil;
import org.kie.api.KieServices;
import org.kie.api.io.Resource;
import org.kie.api.io.ResourceType;
import org.kie.dmn.api.core.DMNContext;
import org.kie.dmn.api.core.DMNModel;
import org.kie.dmn.api.core.DMNResult;
import org.kie.dmn.api.core.DMNRuntime;
import org.openjdk.jmh.annotations.Benchmark;
import org.openjdk.jmh.annotations.BenchmarkMode;
import org.openjdk.jmh.annotations.Fork;
import org.openjdk.jmh.annotations.Level;
import org.openjdk.jmh.annotations.Measurement;
import org.openjdk.jmh.annotations.Mode;
import org.openjdk.jmh.annotations.OutputTimeUnit;
import org.openjdk.jmh.annotations.Scope;
import org.openjdk.jmh.annotations.Setup;
import org.openjdk.jmh.annotations.State;
import org.openjdk.jmh.annotations.Warmup;

@State(Scope.Benchmark)
@Fork(5)
@Warmup(iterations = 5, time = 2)
@Measurement(iterations = 10, time = 2)
@BenchmarkMode(Mode.AverageTime)
@OutputTimeUnit(TimeUnit.MICROSECONDS)
public class MyNewDMNBenchmark {

    private DMNRuntime dmnRuntime;
    private DMNModel dmnModel;
    private DMNContext dmnContext;

    @Setup(Level.Trial)
    public void setupModelAndData() throws IOException {
        // 1. Compile DMN Model once outside the measurement loop
        final Resource resource = KieServices.get().getResources()
                .newClassPathResource("dmn/my_decision_model.dmn")
                .setResourceType(ResourceType.DMN);
        dmnRuntime = DMNUtil.getDMNRuntimeWithResources(false, resource);
        dmnModel = dmnRuntime.getModel(
                "https://kie.apache.org/dmn/_my_model_namespace",
                "MyDecisionModel");

        // 2. Pre-generate input context to avoid measuring test data generation
        dmnContext = dmnRuntime.newContext();
        dmnContext.set("InputDataName", "InputValue");
    }

    @Benchmark
    public DMNResult evaluateModel() {
        // Return result or consume via Blackhole to prevent dead-code elimination
        return dmnRuntime.evaluateAll(dmnModel, dmnContext);
    }
}
```

### Best Practices:
1. **Scope Trial Setup**: Compile the `DMNRuntime` and `DMNModel` in `@Setup(Level.Trial)` under `@State(Scope.Benchmark)` so that concurrent threads share the runtime instance, exactly as in production.
2. **Pre-generate Input Data**: Never generate or parse test data (JSON, CSV, Maps) inside the `@Benchmark` method; do it in `@Setup`.
3. **Consume Output**: Ensure every `@Benchmark` method returns the `DMNResult` or sends it to a JMH `Blackhole` to avoid JIT dead-code elimination.

---

## 7. IDE Debugging Tips

To debug a benchmark in IntelliJ IDEA or Eclipse:
1. Install the **JMH Java Microbenchmark Harness** IDE plugin.
2. Enable annotation processing in your IDE settings.
3. Run with `-f 0` (program argument) or temporarily set `@Fork(0)` so the benchmark runs in the IDE process. In that mode the `@Fork` JVM arguments, including the `logback-dmn-smoke.xml` setting, are not applied.
