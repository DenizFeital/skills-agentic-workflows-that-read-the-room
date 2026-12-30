# Mona's Website Updater: GitHub Agentic Workflow, end to end

Lab: *Agentic Workflows That Read the Room* (GitHub Agentic AI Developer, Module 3)

```mermaid
flowchart TD
    subgraph A["1. Author (human + Copilot Chat)"]
        A1["You write the mission<br/>update-github-info.md (~50 lines)"]
        A2["gh aw compile<br/>update-github-info.lock.yml (2,319 lines)"]
        A3["PR + human merge to main"]
        A1 --> A2 --> A3
    end

    subgraph R["2. Run (GitHub Actions)"]
        R0["Run workflow<br/>(manual dispatch or daily schedule)"]
        R1["activation<br/>who triggered it, allowed?"]
        R2["agent: AI reads 3 sources<br/>github.blog, changelog, awesome-copilot<br/>read-only token + firewall"]
        R3{"detection<br/>2nd AI scans the proposal<br/>injection, secrets, malicious code"}
        R4["safe_outputs<br/>only job with write permission"]
        R5["conclusion"]
        R0 --> R1 --> R2 --> R3
        R3 -- "safe" --> R4 --> R5
        R3 -- "threat found" --> RX["No PR created"]
    end

    subgraph H["3. Human review"]
        H1["Bot opens PR #5<br/>author: github-actions[bot]"]
        H2{"YOU review Files changed<br/>(found the URL bug)"}
        H3["Merge"]
        H4["Close - nothing changes"]
        H1 --> H2
        H2 -- "approve" --> H3
        H2 -- "reject" --> H4
    end

    subgraph S["4. Result"]
        S1["git switch main && git pull"]
        S2["Site shows 4 new cards"]
        S1 --> S2
    end

    A3 --> R0
    R4 --> H1
    H3 --> S1
```

## Key ideas

- **The `.md` is the source; the `.lock.yml` is what Actions runs.** Edit the `.md`, then recompile.
- **The AI never holds the write token.** `agent` reads; `safe_outputs` writes, in a separate job.
- **Defense in depth:** system policy, firewall allow list, read-only token, threat detection, allowed-files limit, human merge.
- **The AI proposes, a human decides.** Nothing reaches `main` without a merge.
- **Every run ends with a recorded outcome:** a PR, `noop`, or `report_incomplete`.
