<a href="https://www.gitskins.com/cards?theme=zen&username=UTSAV-22-DEV">
  <img src="https://www.gitskins.com/api/section/hero?username=UTSAV-22-DEV&amp;theme=zen&amp;style=aura" width="100%" alt="Utsav Kumar · GitHub profile and languages">
</a>

<p align="center">
  <strong>Incoming Developer at Red Hat</strong> <img src="https://cdn.simpleicons.org/redhat/EE0000" width="22" alt=""> &nbsp; · &nbsp; BMS College of Engineering, Bengaluru
</p>

<p align="center">
  <a href="#problem-solving"><strong>Problem solving</strong></a> &nbsp;·&nbsp;
  <a href="#open-source"><strong>Open source</strong></a> &nbsp;·&nbsp;
  <a href="#projects"><strong>Projects</strong></a> &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/utsav-kumar-115441291/">LinkedIn</a> &nbsp;·&nbsp;
  <a href="mailto:utsavkumar1283@gmail.com">Email</a>
</p>

I'm a final-year Computer Science and Business Systems student. I solve algorithm problems in C++ and Python. In open source, I work on Podman Desktop, KubeVirt and IPython.

## Problem solving

<!-- problem-solving:start -->

**2,197 problems solved** across four platforms · **563 active days** · Longest streak of **145 days**

| Profile | Highlights |
| :--- | :--- |
| [**LeetCode**](https://leetcode.com/u/utsav-22-dev/) | **735 solved** · 214 Easy · 395 Medium · **126 Hard** · 500 Days Badge |
| [**CodeChef**](https://www.codechef.com/users/utsavkumar1283) | **1,346 solved** · 11 contests · 1,240 peak rating |
| [**Codolio**](https://codolio.com/profile/cLSAwCOh) | **27 contests** across platforms · 17 awards |

<!-- problem-solving:end -->

## Open source

<!-- contributions:start -->

| Project | What I worked on |
| :--- | :--- |
| **Podman Desktop**<br>🟣 Merged | Added [custom commands for pod terminals](https://github.com/podman-desktop/extension-kubernetes-dashboard/pull/1648) and [font preferences for logs and editors](https://github.com/podman-desktop/extension-kubernetes-dashboard/pull/1661). |
| **IPython**<br>🟣 Merged | [Fixed installation on Cygwin](https://github.com/ipython/ipython/pull/15247) by skipping an unsupported dependency. |
| **Podman AI Lab**<br>🟢 Open | Wrote a [Playwright test for CPU inference](https://github.com/containers/podman-desktop-extension-ai-lab/pull/5221) that checks the UI and asks the model for the capital of France. |
| **KubeVirt**<br>🟢 Open | Proposed a [correction to the per-node logging example](https://github.com/kubevirt/user-guide/pull/1083) so the YAML matches the API schema. |

<!-- contributions:end -->

<details>
<summary><strong>What if a container has no shell? See my Podman fix</strong></summary>

A database container might have `psql` but no `sh`. My change lets you set a command on the pod, then override it for one container.

```yaml
metadata:
  annotations:
    kubernetes-dashboard.podman-desktop.io/shell: /bin/sh
    kubernetes-dashboard.podman-desktop.io/shell.db: psql -U myuser
```

Open the terminal for `db` and the dashboard starts `psql` directly. Other containers inherit the pod's `/bin/sh` setting.

[Read the implementation and tests →](https://github.com/podman-desktop/extension-kubernetes-dashboard/pull/1648/files)

</details>

[Open pull requests ↗](https://github.com/search?q=is%3Apr+is%3Apublic+author%3AUTSAV-22-DEV+is%3Aopen+sort%3Aupdated-desc&type=pullrequests) · [Merged upstream ↗](https://github.com/search?q=is%3Apr+is%3Apublic+author%3AUTSAV-22-DEV+is%3Amerged+-user%3AUTSAV-22-DEV+sort%3Aupdated-desc&type=pullrequests)

## Projects

<!-- projects:start -->

- **[LabLens](https://github.com/UTSAV-22-DEV/lablens)** · A Go CLI that reads model workloads from JSON and flags missing measurements, stopped workloads and resource limit violations.
- **[Twiggy Genie](https://github.com/UTSAV-22-DEV/twiggy-genie)** · A food ordering sandbox with a React UI and eight MCP tools. [Try as guest](https://twiggy-genie-utsav.onrender.com) and build a vegetarian order under ₹500.
- **[Visum](https://github.com/UTSAV-22-DEV/visum)** · Checks how websites appear to AI crawlers. [See why two checks went missing in production](https://github.com/UTSAV-22-DEV/visum/pull/13).
- **[Plasma CI](https://github.com/UTSAV-22-DEV/Plasma-CI)** · A CI simulator that queues builds in SQLite, assigns workers and retries failed jobs.

<!-- projects:end -->

<details>
<summary><strong>Test your debugging instincts · Which LabLens check runs first?</strong></summary>

LabLens sets a limit of **8 CPUs**. A running workload reports **9 CPUs** and has no memory reading. Pick the result to check your answer.

<details>
<summary><code>CPU_EXCEEDED</code></summary>

That would be right if memory were known and within its limit. With no reading, the evaluator returns before it reaches the CPU check.

</details>

<details>
<summary><code>INCOMPLETE</code></summary>

**Correct.** LabLens checks for missing memory first. Supply `4096` MiB and the result changes to `CPU_EXCEEDED`. Supply `8193` MiB and both limits are exceeded, so it returns `MULTIPLE_VIOLATIONS`.

[Read the Go function](https://github.com/UTSAV-22-DEV/lablens/blob/0065c398dc44a517ad4eb80dafcc5a701af6941a/cmd/ai-monitor/evaluator.go) · [See the test cases](https://github.com/UTSAV-22-DEV/lablens/blob/0065c398dc44a517ad4eb80dafcc5a701af6941a/cmd/ai-monitor/evaluator_test.go)

</details>
</details>

[Browse all repositories →](https://github.com/UTSAV-22-DEV?tab=repositories)
