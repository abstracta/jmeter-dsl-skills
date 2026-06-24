# JMeterDSL Agent Skills

A collection of [Agent Skills](https://agentskills.io/) for working with [JMeterDSL](https://abstracta.github.io/jmeter-java-dsl/) — the open-source Java and .NET library for writing JMeter performance tests as code.

These skills extend any compatible AI agent with JMeterDSL-specific behaviors: generating ready-to-run test scripts and answering questions backed by live documentation. More skills are being added over time as common JMeterDSL workflows are identified.

---

## What are Agent Skills?

Agent Skills are a lightweight, open format for giving AI agents specialized knowledge and workflows. A skill is a folder containing a `SKILL.md` file with instructions the agent loads when a relevant task is detected. Skills are supported by a wide range of agents, including Claude Code, Cursor, GitHub Copilot, Gemini CLI, OpenAI Codex, Roo Code, Goose, and many others. See [agentskills.io](https://agentskills.io/) for the full list of compatible agents.

---

## Available Skills

| Skill | Purpose |
|---|---|
| [`jmeterdsl-basic-script`](#jmeterdsl-basic-script) | Generate a basic, functional Java performance test class using JMeterDSL |
| [`jmeterdsl-official-doc`](#jmeterdsl-official-doc) | Answer JMeterDSL questions using the live official documentation and code |

---

## Installation

A skill is installed by placing its folder inside the skills directory your agent reads. The examples below use `.claude/skills/`, which is the path for Claude Code. If you are using a different agent, check its documentation for the correct skills directory.

### Install at project scope (recommended)

Project-scope skills are available only within a specific repository. This is the best starting point — it keeps skills scoped to the projects where they are relevant.

```bash
# From the root of your target project
mkdir -p .claude/skills

# Copy the skill(s) you want
cp -r path/to/jmeterdsl-skills/.claude/skills/jmeterdsl-basic-script .claude/skills/
cp -r path/to/jmeterdsl-skills/.claude/skills/jmeterdsl-official-doc .claude/skills/
```

After copying, your project structure should look like:

```
your-project/
└── .claude/
    └── skills/
        ├── jmeterdsl-basic-script/
        │   ├── SKILL.md
        │   └── assets/
        │       └── GeneratedPerformanceTest.java
        └── jmeterdsl-official-doc/
            └── SKILL.md
```

### Install at other scopes

Many agents support installing skills at a user or global scope so they are available across all your projects. For example, in Claude Code you can place skills under `~/.claude/skills/`. Check your agent's documentation for the equivalent path.

### Verify installation

Once the files are in place, a quick an easy way to verify the installation is starting a new agent session in your project and ask:

> "What skills do you have loaded?"

The agent should list `jmeterdsl-basic-script` and `jmeterdsl-official-doc` among its available skills.

---

## Skills Reference

### jmeterdsl-basic-script

Generates a basic, ready-to-run JUnit test class using the JMeterDSL Java API. The output follows best practices for continuous performance testing in CI pipelines: named constants for all tunable values, a response content assertion, and three automated pass/fail criteria — P90 latency, error rate, and throughput.

**When the agent should use this skill:**
- "Write a performance test for `https://my-api.com/checkout`"
- "Add a JMeter load test to my Maven project"
- "Generate a JMeterDSL script that checks P90 stays under 2 seconds"
- "Create a performance smoke test I can run in CI"
- Any request for a basic JMeterDSL test, even without specifying metrics by name

**What gets generated:**

A single Java source file with:

- Named constants at class level (`THREADS`, `ITERATIONS`, `P90_LIMIT_MS`, `MAX_ERROR_RATE_PCT`, `MIN_RPS`) so test parameters are easy to tune without touching test logic
- A `testPlan()` with `threadGroup()` and `httpSampler()`, plus a `responseAssertion()` to catch unexpected responses
- `SampleErrorAction.START_NEXT_ITERATION` so a single failed request doesn't abort the entire thread group — essential for getting accurate load test statistics
- Three `assertThat(...)` statements that fail the JUnit test if P90, error rate, or throughput fall outside the configured thresholds

**Example interaction:**

```
You: Generate a JMeterDSL performance test for https://api.example.com/products
     that checks the response contains "products"

Agent: [generates the following class]
```

```java
package org.example.performance;

import static org.assertj.core.api.Assertions.assertThat;
import static us.abstracta.jmeter.javadsl.JmeterDsl.*;
import us.abstracta.jmeter.javadsl.core.TestPlanStats;
import us.abstracta.jmeter.javadsl.core.threadgroups.BaseThreadGroup.SampleErrorAction;

import java.time.Duration;
import org.junit.jupiter.api.Test;

public class ProductsApiPerformanceTest {

  private static final int THREADS = 10;
  private static final int ITERATIONS = 10;
  private static final long P90_LIMIT_MS = 1500;
  private static final double MAX_ERROR_RATE_PCT = 1.0;
  private static final double MIN_RPS = 1.0;

  @Test
  public void testPerformance() throws Exception {
    TestPlanStats stats = testPlan(
        threadGroup(THREADS, ITERATIONS,
            httpSampler("https://api.example.com/products")
                .children(
                    responseAssertion().containsSubstrings("products")
                )
        )
        .sampleErrorAction(SampleErrorAction.START_NEXT_ITERATION)
    ).run();

    assertThat(stats.overall().sampleTime().perc90())
        .isLessThan(Duration.ofMillis(P90_LIMIT_MS));

    double errorRate = stats.overall().samplesCount() > 0
        ? stats.overall().errorsCount() * 100.0 / stats.overall().samplesCount()
        : 0.0;
    assertThat(errorRate).isLessThan(MAX_ERROR_RATE_PCT);

    Duration testDuration = stats.duration();
    double seconds = testDuration.toMillis() / 1000.0;
    double rps = seconds > 0 ? stats.overall().samplesCount() / seconds : 0.0;
    assertThat(rps).isGreaterThanOrEqualTo(MIN_RPS);
  }
}
```

**If the target URL is not provided**, the agent will ask for it before generating. If a URL is provided but no expected response text is given, the script is generated with a `// TODO: set expected content before running` placeholder so the file compiles and runs while making the missing input visible.

---

### jmeterdsl-official-doc

Answers JMeterDSL questions by fetching and reading the live official documentation before responding. When the documentation doesn't cover a specific topic, it retrieves the relevant source file directly from JMeterDSL code and answers based on that. This ensures answers always reflect the current version of the library and code — not potentially stale training data.

Covers both JMeterDSL flavors:
- **Java** (`jmeter-java-dsl`): https://abstracta.github.io/jmeter-java-dsl/guide/
- **.NET** (`jmeter-dotnet-dsl`): https://abstracta.github.io/jmeter-dotnet-dsl/guide/

**When the agent should use this skill:**
- "How do I add a cookie manager in JMeterDSL?"
- "What's the difference between `threadGroup` and `rpsThreadGroup`?"
- "How do I run tests in BlazeMeter using JMeterDSL?"
- "Show me how to use the JMeterDSL recorder"
- "How do I convert a `.jmx` file to JMeterDSL code?"
- Any question about JMeterDSL syntax, components, or configuration — even without saying "JMeterDSL" if the context makes it clear

**What you get:**

- Answers sourced directly from the official docs, with a citation to the specific section or URL anchor used
- Code examples that are minimal but complete: always include the necessary imports, `testPlan()` wrapper, and a `run()` or `show()` call — no guessing about surrounding structure
- Code in the correct flavor (Java or .NET) matched to your context
- An explicit statement when a feature is not yet documented, rather than a guessed answer

**Example interactions:**

```
You: How do I add think time between requests in JMeterDSL?

Agent: [fetches the official docs, then answers]
According to the JMeterDSL guide (Timers section), you can add think time using
`uniformRandomTimer()` as a child of a sampler or thread group:

import static us.abstracta.jmeter.javadsl.JmeterDsl.*;
import java.time.Duration;

testPlan(
  threadGroup(10, 100,
    httpSampler("https://example.com"),
    uniformRandomTimer(Duration.ofMillis(500), Duration.ofMillis(1500))
  )
).run();

Source: https://abstracta.github.io/jmeter-java-dsl/guide/#timers
```

```
You: How do I scale my JMeterDSL tests using Azure Load Testing?

Agent: [fetches the relevant docs section and answers with a complete example]
```

**Note:** If your question could apply to either Java or .NET, the agent will ask which flavor you need before fetching. The two APIs differ significantly, and a wrong-flavor answer can silently produce broken code.

---

## Coming Soon

Additional skills are planned to cover more JMeterDSL workflows.

Watch this repository for new skill releases.

---

## About JMeterDSL

[JMeterDSL](https://abstracta.github.io/jmeter-java-dsl/) is an open-source project by [Abstracta](https://abstracta.us) that lets you write Apache JMeter performance tests as code — in Java or .NET — without the JMeter GUI. Tests run as standard JUnit tests, integrate naturally with Maven/Gradle/CI pipelines, and can scale to distributed cloud execution.

- Java library: [jmeter-java-dsl on GitHub](https://github.com/abstracta/jmeter-java-dsl)
- .NET library: [jmeter-dotnet-dsl on GitHub](https://github.com/abstracta/jmeter-dotnet-dsl)
- Documentation: https://abstracta.github.io/jmeter-java-dsl/guide/
