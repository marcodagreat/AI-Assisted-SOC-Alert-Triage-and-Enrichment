# AI-assisted SOC alert triage and enrichment

**Windows authentication and Remote Desktop investigations in a Proxmox cyber range**  
Subryan Karpen · Splunk Enterprise · Python · n8n · Ollama

One of my lab accounts recorded **17 failed logons in about six seconds**. A successful Remote Desktop (RDP) logon followed **155 seconds after the last failure**. I wanted to know whether a local AI workflow could help me investigate that sequence while keeping the original Windows records in view.

![Splunk dashboard showing 12 enriched RDP incidents, 12 validation passes, zero rejections and 12 requiring analyst review](images/dashboard.webp)

*In the selected 24-hour window, all 12 enriched RDP incidents passed the configured checks. All 12 still required analyst review.* These counters describe workflow outcomes. They do not measure model accuracy, detection coverage or the number of confirmed compromises.

## Why I built this lab

I started in VirtualBox with Active Directory users and permissions, then added Splunk to investigate reconnaissance and brute-force simulations. Moving to Proxmox gave me enough capacity to run a dedicated AI server alongside the systems I was monitoring.

I revisited a scenario I had already investigated manually. My goal was to give an analyst the timeline, the underlying event records and two useful questions to follow up on. I kept escalation and containment decisions with the analyst.

## Lab architecture

![Cyber range showing the server subnet, virtual pfSense firewall, management VM, Windows targets and Kali test machine](images/topology.webp)

*My logical network layout. The diagram masks subnet details. The screenshots below use lab accounts and internal addresses.*

I used Windows 11 and Windows Server 2022 with Active Directory as test systems. Splunk Universal Forwarders collected the Windows logs. The authentication evidence below comes from the Windows Security log. Sysmon provided additional endpoint context.

### Local services

![Docker listing showing n8n, Open WebUI and Ollama running on the Ubuntu AI server](images/docker.webp)

I deployed n8n and Ollama on Ubuntu with Docker. Open WebUI was also running. The automated workflow calls Ollama directly. In a separate test, I disabled the lab WAN connection and confirmed the local model could still answer a prompt. That test covered local inference only.

## Two workflows for two different questions

Splunk searches the event data. My Python integration sends selected results to an authenticated n8n webhook. The integration returns enrichment to Splunk through HTTP Event Collector (HEC). The screenshots show the n8n portion of each workflow.

### 1. What happened during one failed logon?

![Windows Logon Triage workflow showing the manual trigger and webhook reaching the Ollama HTTP request](images/windows-workflow.webp)

I used the manual trigger to test the model request and the webhook to accept events from the integration. The AI Triage panel pairs each event with a model identifier and suggested checks.

![AI Triage panel showing Windows failed logons and Llama 3.2 3B suggestions](images/triage.webp)

For example, record `165331` appears in both the summary above and the detail view below. The detail view shows a network logon for `tsmith` on `Target-PC`. Windows reported an unknown username or bad password. I would verify the account state before assuming why authentication failed.

![Enriched Failed Logon Details showing source, account, logon type, reason and missing evidence](images/failed-details.webp)

*The detail view distinguishes network logons from an interactive event with a loopback address. I would not count that loopback entry as a second remote machine.*

### 2. What should I check after a successful RDP logon?

![RDP Correlation Triage v3 showing the webhook, input validation, approved action selection and AI action validation](images/rdp-workflow.webp)

For correlated incidents, I narrowed the model’s job. The v3 workflow checks the incoming evidence, asks Ollama to select from approved investigation actions and validates the returned choices. The recommendations are for a human to review. The workflow does not block addresses, disable accounts or end sessions.

## Case study · Following one incident across three panels

### Step 1 · Identify the burst

![Repeated Failed Logons panel showing 17 failures for tsmith on Target-PC and a High severity label](images/repeated.webp)

On December 22, 2026, Splunk grouped 17 failed logons for `tsmith` from the same source against `Target-PC`. The first appeared at 21:23:48.925 and the last at 21:23:54.992. The panel marked this group **High**. I used the record numbers to follow that specific burst into the correlation view.

### Step 2 · Match the success to the failures

![Failed Logons Followed by RDP Success showing 17 failures followed by success record 165240 after 155 seconds](images/correlation.webp)

| Evidence | Value from the selected row |
| --- | --- |
| Target and account | `Target-PC` · `tsmith` |
| Failed logons | Event ID 4625 · records `165192` through `165208` |
| Successful RDP logon | Event ID 4624 · record `165240` at 21:26:29.951 |
| Time since last failure | 155.0 seconds |
| Other test cases | The same panel also shows single failures before a success and tests against `ADDC01`. |

The one-failure examples helped me distinguish a correlation from a verdict. Someone correcting a mistyped password can produce that sequence. I would check whether the account normally connects from that source and whether the user expected the session.

### Step 3 · Review the recommendations

![Investigation recommendations for success record 165240 alongside validation status and the outcome chart](images/recommendations.webp)

I matched success record **165240** to the third row. The model suggested checking the authentication package used for the session and reviewing activity on the target after logon. The row shows **PASSED** and **Required** together. One is the workflow’s validation result. The other is the analyst’s responsibility.

**Disposition** — I initiated the session as part of an authorized lab test. In a live investigation, I would verify access with the account owner and examine subsequent endpoint activity before deciding whether to escalate. The sequence alone cannot establish who controlled the account.

## Troubleshooting and retesting

| What I observed | How I investigated it |
| --- | --- |
| Other AI summaries appeared while the RDP panel stayed empty. | I compared the source search with the correlated incident and investigated the evidence validation step separately. |
| Earlier matching logic depended on the original account and host. | I broadened the criteria and varied users and destinations across the workstation and domain controller. |
| A successful test from one address left source coverage uncertain. | I repeated tests from Kali and the Ubuntu management VM. Both source addresses appeared and passed validation. The correlation and recommendation panels show matching records 165349 and 165293 for the two sources. |
| Time filters made results difficult to compare. | I aligned the time controls and separated the enrichment panels into their own dashboard. |

## Where the local model overreached

I also gave Llama 3.2 3B a simulated authentication scenario directly in the terminal. This was a separate prompt experiment. It bypassed the approved-action workflow above.

![Standalone Ollama prompt and response with a proposed classification and containment recommendation](images/ollama.webp)

[Open the 16-second terminal demonstration](media/ollama-demo.mp4) · Silent screen recording

| Model output | My assessment |
| --- | --- |
| Classified the connection as unauthorized | The prompt supplied a logon sequence without evidence about permission. I would keep authorization open. |
| Labeled TA0002 as Privilege Escalation | MITRE identifies [TA0002 as Execution](https://attack.mitre.org/tactics/TA0002/) and [TA0004 as Privilege Escalation](https://attack.mitre.org/tactics/TA0004/). The supplied events alone establish neither tactic. |
| Recommended immediately terminating the session and blocking the source | I would first verify the evidence and apply the incident response playbook. The model had no authority to execute these actions. |

The most useful lesson was seeing a plausible answer go beyond the evidence. Restricting the available actions makes the output easier to review. I still need the event records to judge whether the suggestions fit the case.

## Next steps

- Extend enrichment to Linux authentication events.
- Show when each processing stage last succeeded and why a record was rejected.
- Compare manual and assisted reviews of the same cases for elapsed time, missing evidence and unsupported claims.

This repository documents my implementation and test evidence. It excludes credentials, deployment scripts and live workflow exports.
