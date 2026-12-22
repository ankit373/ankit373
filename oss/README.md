# Open-source contributions

Refreshed daily by `.github/workflows/oss-tracker.yml`, last run 2026-12-22 23:43 UTC. The data is in [tracker.csv](tracker.csv); this page is generated from it. Only the `notes` column of the CSV is edited by hand.

**74 merged, 44 open, 21 closed without merging**, across 29 projects. Pull requests to repositories I own or that belong to my employers are not listed.

## Changed in the last 7 days

- 2026-12-22 [grafana/mcp-grafana#2005](https://github.com/grafana/mcp-grafana/pull/2005) fix(alerting): list contact points the provisioning API skips and limit by contact point: new PR
- 2026-12-22 [vllm-project/semantic-router#9750](https://github.com/vllm-project/semantic-router/pull/9750) [Bug] Helm: document the CRD step for chart upgrades: new PR
- 2026-12-22 [vllm-project/semantic-router#9698](https://github.com/vllm-project/semantic-router/pull/9698) [Bug] k8s: let a new router replica serve the last active generation: new PR
- 2026-12-22 [vllm-project/semantic-router#9400](https://github.com/vllm-project/semantic-router/pull/9400) [Bug] Helm: pass service.metrics.targetPort to the Router as -metrics-port: waiting on: reviewer follow-up → merge (approved); review decision: review_required → approved
- 2026-12-22 [shridarpatil/whatomate#572](https://github.com/shridarpatil/whatomate/pull/572) fix(queue): recreate the consumer group when Redis loses it: state: open → merged; waiting on: first review → done
- 2026-12-22 [vllm-project/semantic-router#9132](https://github.com/vllm-project/semantic-router/pull/9132) [Bug] Keep a Kubernetes profile's observability flags on a default vllm-sr serve: state: open → closed; waiting on: merge (approved) → done
- 2026-12-22 [vllm-project/semantic-router#4299](https://github.com/vllm-project/semantic-router/pull/4299) [Feature] Add extraContainers to the semantic-router Helm chart: state: open → closed; waiting on: reviewer follow-up → done
- 2026-12-20 [vllm-project/semantic-router#9401](https://github.com/vllm-project/semantic-router/pull/9401) [Bug] Helm: provision the Router dashboard in the bundled Grafana: new PR
- 2026-12-19 [grafana/mcp-grafana#1985](https://github.com/grafana/mcp-grafana/pull/1985) fix(oncall): report on-call users whose lookup failed: new PR
- 2026-12-19 [grafana/mcp-grafana#1984](https://github.com/grafana/mcp-grafana/pull/1984) fix(prometheus): accept histogram names with the _bucket suffix: new PR
- 2026-12-19 [grafana/mcp-grafana#1978](https://github.com/grafana/mcp-grafana/pull/1978) docs: list query_datasource under --disable-query and fix the grafana_api_request note: new PR
- 2026-12-19 [vllm-project/semantic-router#9133](https://github.com/vllm-project/semantic-router/pull/9133) [Bug] Helm: drop the unwired Grafana admin keys and reject them at render: state: open → merged; waiting on: reviewer follow-up → done; review decision: none → approved
- 2026-12-18 [grafana/mcp-grafana#1963](https://github.com/grafana/mcp-grafana/pull/1963) fix(elasticsearch): accept concrete indices on time-based OpenSearch patterns: state: open → merged; waiting on: first review → done; review decision: review_required → approved
- 2026-12-18 [grafana/mcp-grafana#1941](https://github.com/grafana/mcp-grafana/pull/1941) feat(run_panel_query): run Zabbix metrics, item ID and multi-metric table panels: state: open → merged; waiting on: reviewer follow-up → done; review decision: review_required → approved
- 2026-12-18 [grafana/mcp-grafana#1940](https://github.com/grafana/mcp-grafana/pull/1940) fix(loki): cap query_loki_logs results with a byte budget: state: open → merged; waiting on: reviewer follow-up → done; review decision: review_required → approved
- 2026-12-17 [grafana/mcp-grafana#1960](https://github.com/grafana/mcp-grafana/pull/1960) fix(tempo): drop query_tempo_metrics from the attribute values note: new PR
- 2026-12-17 [grafana/mcp-grafana#1956](https://github.com/grafana/mcp-grafana/pull/1956) fix(navigation): generate_deeplink takes multiple values for one query param: state: open → merged; waiting on: first review → done; review decision: review_required → approved
- 2026-12-17 [grafana/mcp-grafana#1955](https://github.com/grafana/mcp-grafana/pull/1955) fix(tempo): keep tempo discovery tools under --disable-query: state: open → merged; waiting on: first review → done; review decision: review_required → approved
- 2026-12-17 [grafana/mcp-grafana#1950](https://github.com/grafana/mcp-grafana/pull/1950) fix(incident): page list_incidents with a cursor: state: open → merged; waiting on: first review → done; review decision: review_required → approved
- 2026-12-17 [grafana/mcp-grafana#1846](https://github.com/grafana/mcp-grafana/pull/1846) feat(tools): send progress notifications from long-running tools: state: open → merged; waiting on: first review → done; review decision: review_required → approved
- 2026-12-17 [vllm-project/semantic-router#4935](https://github.com/vllm-project/semantic-router/pull/4935) [Feature] Add the AMD AI PC CPU profile and recipe: state: open → merged; waiting on: merge (approved) → done
- 2026-12-15 [grafana/faro-web-sdk#2421](https://github.com/grafana/faro-web-sdk/pull/2421) feat(replay): pause recording while the tab is hidden: new PR
- 2026-12-15 [grafana/pyroscope#6240](https://github.com/grafana/pyroscope/pull/6240) fix(profilecli): keep span and trace ids in replay dumps: new PR
- 2026-12-15 [vllm-project/semantic-router#8831](https://github.com/vllm-project/semantic-router/pull/8831) [Bug] Reject mounts at /app/config-live when Helm live reload is on: state: open → closed; waiting on: reviewer follow-up → done

## Open (44)

| PR | Waiting on | Blockers | CI | Days since a reply | Notes |
|---|---|---|---|---|---|
| [EleutherAI/lm-evaluation-harness#4584](https://github.com/EleutherAI/lm-evaluation-harness/pull/4584) make trust_remote_code=false block task-level remote code | reviewer follow-up |  | pass | 41 |  |
| [NVIDIA-NeMo/Gym#5923](https://github.com/NVIDIA-NeMo/Gym/pull/5923) fix(judge): read the last verdict label in text_to_sql, labbench2_vlm and math_with_autograder | first review |  | pass | 42 |  |
| [NVIDIA-NeMo/Gym#5919](https://github.com/NVIDIA-NeMo/Gym/pull/5919) fix(math_with_judge): verify only the final boxed answer | first review |  | pass | 42 |  |
| [actions/actions-runner-controller#4594](https://github.com/actions/actions-runner-controller/pull/4594) fix: ignore duplicate workflow_job completed events for a job already scaled down | first review | CI not run or pending | none | 139 | Brought up to date with master and tested locally. CI needs a maintainer's approval to run. |
| [actions/actions-runner-controller#4593](https://github.com/actions/actions-runner-controller/pull/4593) fix: don't double-count webhook capacity reservations in PercentageRunnersBusy | first review | CI not run or pending | none | 140 | Brought up to date with master and tested locally. CI needs a maintainer's approval to run. |
| [element-hq/dendrite#3715](https://github.com/element-hq/dendrite/pull/3715) fix(docker): pass the TLS flags the compose file's own README requires | reviewer follow-up | behind base | pass | 95 |  |
| [grafana/faro-web-sdk#2421](https://github.com/grafana/faro-web-sdk/pull/2421) feat(replay): pause recording while the tab is hidden | first review |  | pass | 7 |  |
| [grafana/grafana#137669](https://github.com/grafana/grafana/pull/137669) Auth: Let signed-out probes reach /livez and /readyz | reviewer follow-up | CI not run or pending | pending | 7 |  |
| [grafana/loki#26414](https://github.com/grafana/loki/pull/26414) fix: Match non-ASCII case pairs in case-insensitive contains filters | first review |  | pass | 41 |  |
| [grafana/loki#26383](https://github.com/grafana/loki/pull/26383) fix(querier): Log cancelled queries at debug instead of error | first review |  | pass | 42 |  |
| [grafana/loki#24781](https://github.com/grafana/loki/pull/24781) fix: Apply the configured log level to AWS SDK log output | reviewer follow-up |  | pass | 42 |  |
| [grafana/loki#24421](https://github.com/grafana/loki/pull/24421) fix: Anchor label filter regexes to the whole label value | reviewer follow-up | conflicts | pass | 95 |  |
| [grafana/loki#23784](https://github.com/grafana/loki/pull/23784) fix: Give each tenant its own request in multi-tenant queries | first review |  | pass | 138 |  |
| [grafana/mcp-grafana#2005](https://github.com/grafana/mcp-grafana/pull/2005) fix(alerting): list contact points the provisioning API skips and limit by contact point | first review |  | pass | 0 |  |
| [grafana/mcp-grafana#1985](https://github.com/grafana/mcp-grafana/pull/1985) fix(oncall): report on-call users whose lookup failed | first review |  | pass | 3 |  |
| [grafana/mcp-grafana#1984](https://github.com/grafana/mcp-grafana/pull/1984) fix(prometheus): accept histogram names with the _bucket suffix | first review |  | pass | 3 |  |
| [grafana/mcp-grafana#1978](https://github.com/grafana/mcp-grafana/pull/1978) docs: list query_datasource under --disable-query and fix the grafana_api_request note | first review |  | pass | 3 |  |
| [grafana/pyroscope#6240](https://github.com/grafana/pyroscope/pull/6240) fix(profilecli): keep span and trace ids in replay dumps | first review |  | pass | 7 |  |
| [grafana/pyroscope#6092](https://github.com/grafana/pyroscope/pull/6092) feat(vcs): add .NET source finder | reviewer follow-up |  | pass | 12 |  |
| [grafana/pyroscope#6077](https://github.com/grafana/pyroscope/pull/6077) feat(helm): validate architecture.storage values | first review |  | pass | 42 |  |
| [grafana/pyroscope#6076](https://github.com/grafana/pyroscope/pull/6076) fix(vcs): resolve Kotlin files from Java mappings | first review |  | pass | 42 |  |
| [grafana/pyroscope-dotnet#500](https://github.com/grafana/pyroscope-dotnet/pull/500) feat(profiler): send pdb source file and start line in pprof | first review |  | pass | 13 |  |
| [grafana/pyroscope-rs#635](https://github.com/grafana/pyroscope-rs/pull/635) fix(timer): wake the timer thread when listeners are dropped | first review | behind base | pass | 22 |  |
| [grafana/scenes#1722](https://github.com/grafana/scenes/pull/1722) VizPanel: Keep field values shared through a results stream during cleanup | merge (approved) | CI failing | fail | 12 |  |
| [gravitational/teleport#69818](https://github.com/gravitational/teleport/pull/69818) Web: Load every role in the user roles dropdown | CI fix | CI failing | fail | 82 |  |
| [gravitational/teleport#69817](https://github.com/gravitational/teleport/pull/69817) Web: Do not repeat a label filter that is already applied | CI fix | CI failing | fail | 82 |  |
| [helm/helm#32721](https://github.com/helm/helm/pull/32721) fix(list): honor AllNamespaces in action.List without mutating the config | first review |  | pass | 79 |  |
| [helm/helm#32720](https://github.com/helm/helm/pull/32720) fix(schema): resolve relative $ref in values.schema.json from the chart's files | first review |  | pass | 79 |  |
| [helm/helm#32719](https://github.com/helm/helm/pull/32719) fix(plugin): stop the git fsmonitor daemon before copying a cloned plugin | first review |  | pass | 79 |  |
| [helm/helm-www#2272](https://github.com/helm/helm-www/pull/2272) docs(topics): describe relative $ref in values.schema.json | first review |  | pass | 79 |  |
| [kubernetes-sigs/karpenter#3308](https://github.com/kubernetes-sigs/karpenter/pull/3308) fix: attribute failed disruption validations to a NodePool and policy | first review | CI not run or pending | pending | 105 |  |
| [kubernetes/autoscaler#10269](https://github.com/kubernetes/autoscaler/pull/10269) fix: guard optional AcceleratorCount when building the AWS template node | reviewer follow-up |  | pass | 75 |  |
| [ollama/ollama#17548](https://github.com/ollama/ollama/pull/17548) server: return the upstream status from /api/embeddings | first review | CI not run or pending | none | 140 |  |
| [ollama/ollama#17542](https://github.com/ollama/ollama/pull/17542) llm: warn when a model is loaded entirely on CPU | reviewer follow-up | CI not run or pending | none | 141 |  |
| [open-thought/reasoning-gym#590](https://github.com/open-thought/reasoning-gym/pull/590) Keep bf difficulty 3 programs inside 8-bit cells | reviewer follow-up | CI not run or pending | none | 37 |  |
| [open-thought/reasoning-gym#589](https://github.com/open-thought/reasoning-gym/pull/589) Check puzzle24 answers use the item's numbers | first review | CI not run or pending | none | 42 |  |
| [open-thought/reasoning-gym#588](https://github.com/open-thought/reasoning-gym/pull/588) Fix game_of_life density config and trivial-answer reward | first review | CI not run or pending | none | 42 |  |
| [pytorch/rl#4718](https://github.com/pytorch/rl/pull/4718) [Test] Fix flaky test_complex_replay_buffer_configuration | reviewer follow-up | CI not run or pending | none | 41 |  |
| [vllm-project/semantic-router#9750](https://github.com/vllm-project/semantic-router/pull/9750) [Bug] Helm: document the CRD step for chart upgrades | reviewer follow-up | CI not run or pending | pending | 0 |  |
| [vllm-project/semantic-router#9698](https://github.com/vllm-project/semantic-router/pull/9698) [Bug] k8s: let a new router replica serve the last active generation | reviewer follow-up | CI not run or pending | pending | 0 |  |
| [vllm-project/semantic-router#9401](https://github.com/vllm-project/semantic-router/pull/9401) [Bug] Helm: provision the Router dashboard in the bundled Grafana | reviewer follow-up |  | pass | 2 |  |
| [vllm-project/semantic-router#9400](https://github.com/vllm-project/semantic-router/pull/9400) [Bug] Helm: pass service.metrics.targetPort to the Router as -metrics-port | merge (approved) | CI not run or pending | pending | 1 |  |
| [vllm-project/semantic-router#4323](https://github.com/vllm-project/semantic-router/pull/4323) [Bug] Derive Anthropic content extension checks from the direction-aware variant allow-list | re-review (fix pushed) | CI not run or pending | pending | 42 | Related to #4319. Handling of toolset_name on responses is being discussed in review. |
| [vllm-project/semantic-router#2767](https://github.com/vllm-project/semantic-router/pull/2767) [Config] Gate canonical input on a supported version | re-review (fix pushed) | conflicts; CI not run or pending | pending | 9 |  |

## Merged (74)

| PR | Merged | By |
|---|---|---|
| [shridarpatil/whatomate#572](https://github.com/shridarpatil/whatomate/pull/572) fix(queue): recreate the consumer group when Redis loses it | 2026-12-21 | shridarpatil |
| [vllm-project/semantic-router#9133](https://github.com/vllm-project/semantic-router/pull/9133) [Bug] Helm: drop the unwired Grafana admin keys and reject them at render | 2026-12-19 | mergify |
| [grafana/mcp-grafana#1963](https://github.com/grafana/mcp-grafana/pull/1963) fix(elasticsearch): accept concrete indices on time-based OpenSearch patterns | 2026-12-18 | sd2k |
| [grafana/mcp-grafana#1941](https://github.com/grafana/mcp-grafana/pull/1941) feat(run_panel_query): run Zabbix metrics, item ID and multi-metric table panels | 2026-12-18 | sd2k |
| [grafana/mcp-grafana#1940](https://github.com/grafana/mcp-grafana/pull/1940) fix(loki): cap query_loki_logs results with a byte budget | 2026-12-18 | sd2k |
| [grafana/mcp-grafana#1960](https://github.com/grafana/mcp-grafana/pull/1960) fix(tempo): drop query_tempo_metrics from the attribute values note | 2026-12-17 | sd2k |
| [grafana/mcp-grafana#1956](https://github.com/grafana/mcp-grafana/pull/1956) fix(navigation): generate_deeplink takes multiple values for one query param | 2026-12-17 | sd2k |
| [grafana/mcp-grafana#1955](https://github.com/grafana/mcp-grafana/pull/1955) fix(tempo): keep tempo discovery tools under --disable-query | 2026-12-17 | sd2k |
| [grafana/mcp-grafana#1950](https://github.com/grafana/mcp-grafana/pull/1950) fix(incident): page list_incidents with a cursor | 2026-12-17 | sd2k |
| [vllm-project/semantic-router#4935](https://github.com/vllm-project/semantic-router/pull/4935) [Feature] Add the AMD AI PC CPU profile and recipe | 2026-12-17 | mergify |
| [grafana/mcp-grafana#1846](https://github.com/grafana/mcp-grafana/pull/1846) feat(tools): send progress notifications from long-running tools | 2026-12-16 | sd2k |
| [grafana/faro-javascript-bundler-plugins#704](https://github.com/grafana/faro-javascript-bundler-plugins/pull/704) fix(faro-cli)!: upload with fetch instead of curl | 2026-12-11 | eskirk |
| [vllm-project/semantic-router#7489](https://github.com/vllm-project/semantic-router/pull/7489) [Bug] Model runtime: keep the calibration peak when a memory sample is missing | 2026-11-28 | mergify |
| [grafana/mcp-grafana#1690](https://github.com/grafana/mcp-grafana/pull/1690) feat: add per-user mode and a per-call identity log | 2026-11-24 | sd2k |
| [shridarpatil/whatomate#578](https://github.com/shridarpatil/whatomate/pull/578) fix(contacts): use the bs_uid column when storing and looking up BSUID | 2026-11-24 | shridarpatil |
| [grafana/mcp-grafana#1700](https://github.com/grafana/mcp-grafana/pull/1700) fix(hints): treat duration-expression offsets as shifted | 2026-11-23 | sd2k |
| [grafana/mcp-grafana#1699](https://github.com/grafana/mcp-grafana/pull/1699) feat(auth): read the server auth token from a configurable header | 2026-11-23 | sd2k |
| [grafana/mcp-grafana#1691](https://github.com/grafana/mcp-grafana/pull/1691) feat(hints): name the cause of empty Prometheus and Loki results | 2026-11-23 | sd2k |
| [grafana/mcp-grafana#1572](https://github.com/grafana/mcp-grafana/pull/1572) feat(loki): optional format=loki for loki's native query_range shape | 2026-11-20 | sd2k |
| [grafana/faro-web-sdk#2373](https://github.com/grafana/faro-web-sdk/pull/2373) feat(web-sdk): make frustration detection thresholds configurable | 2026-11-16 | eskirk |
| [grafana/grafana-cloudwatch-datasource#714](https://github.com/grafana/grafana-cloudwatch-datasource/pull/714) fix: bound the OAM monitoring-account lookup before Logs queries | 2026-11-16 | adamyeats |
| [grafana/mcp-grafana#1609](https://github.com/grafana/mcp-grafana/pull/1609) fix: don't put the grafana client in search and team error text | 2026-11-16 | sd2k |
| [vllm-project/semantic-router#5281](https://github.com/vllm-project/semantic-router/pull/5281) [Feature] Skip shadow dispatch when the shadow model lacks a requested modality | 2026-11-14 | Bevisy |
| [grafana/grafana#137670](https://github.com/grafana/grafana/pull/137670) Folders: Return 404 instead of 500 when a folder is not found | 2026-11-13 | pstibrany |
| [grafana/mcp-grafana#1591](https://github.com/grafana/mcp-grafana/pull/1591) fix(alerting): page rules until label selectors fill rule_limit | 2026-11-13 | sd2k |
| [grafana/loki#26382](https://github.com/grafana/loki/pull/26382) fix(deps): Update hedgedhttp to v0.9.2 to stop leaking request contexts | 2026-11-12 | chaudum |
| [grafana/mcp-grafana#1567](https://github.com/grafana/mcp-grafana/pull/1567) fix: send the docs index fetch and usage stats through the socks5 proxy | 2026-11-12 | sd2k |
| [grafana/mcp-grafana#1566](https://github.com/grafana/mcp-grafana/pull/1566) fix: default --grafana-timeout to 30s | 2026-11-11 | sd2k |
| [grafana/mcp-grafana#1563](https://github.com/grafana/mcp-grafana/pull/1563) fix(ds-query): use --grafana-timeout for datasource query tools | 2026-11-11 | sd2k |
| [grafana/mcp-grafana#1552](https://github.com/grafana/mcp-grafana/pull/1552) fix(alerting): treat a missing alertmanager implementation as cortex | 2026-11-11 | sd2k |
| [grafana/mcp-grafana#1540](https://github.com/grafana/mcp-grafana/pull/1540) fix(cloudwatch): keep series separate when a query returns several | 2026-11-11 | sd2k |
| [element-hq/synapse#20282](https://github.com/element-hq/synapse/pull/20282) Fix federated media downloads failing when a multipart response is split across chunks | 2026-11-10 | devonh |
| [grafana/mcp-grafana#1554](https://github.com/grafana/mcp-grafana/pull/1554) fix(loki): default label tools to the last hour | 2026-11-10 | sd2k |
| [grafana/mcp-grafana#1548](https://github.com/grafana/mcp-grafana/pull/1548) fix(incident): use basic auth when no service account token is set | 2026-11-10 | sd2k |
| [grafana/mcp-grafana#1547](https://github.com/grafana/mcp-grafana/pull/1547) fix(oncall): return one page in proxy mode when page is omitted | 2026-11-10 | sd2k |
| [grafana/mcp-grafana#1546](https://github.com/grafana/mcp-grafana/pull/1546) fix(rendering): convert RFC3339 time ranges in get_panel_image | 2026-11-10 | sd2k |
| [grafana/mcp-grafana#1539](https://github.com/grafana/mcp-grafana/pull/1539) fix(elasticsearch): say unix timestamps are milliseconds | 2026-11-10 | sd2k |
| [grafana/mcp-grafana#1538](https://github.com/grafana/mcp-grafana/pull/1538) fix(pyroscope): wrap bare matchers in the label list tools | 2026-11-10 | sd2k |
| [grafana/mcp-grafana#1537](https://github.com/grafana/mcp-grafana/pull/1537) fix(run_panel_query): support Amazon and Azure Prometheus datasources | 2026-11-10 | sd2k |
| [grafana/mcp-grafana#1536](https://github.com/grafana/mcp-grafana/pull/1536) fix(tempo): send a time range when listing attribute names and values | 2026-11-10 | sd2k |
| [grafana/mcp-grafana#1530](https://github.com/grafana/mcp-grafana/pull/1530) fix(loki): return logs for instant queries on VictoriaLogs | 2026-11-10 | sd2k |
| [grafana/mcp-grafana#1529](https://github.com/grafana/mcp-grafana/pull/1529) refactor(quickwit): reuse esTimestamp | 2026-11-10 | sd2k |
| [grafana/mcp-grafana#1527](https://github.com/grafana/mcp-grafana/pull/1527) fix(run_panel_query): honour panel and datasource interval limits in $__interval | 2026-11-10 | sd2k |
| [grafana/mcp-grafana#1525](https://github.com/grafana/mcp-grafana/pull/1525) fix(dashboard): reject variables saved without a value | 2026-11-10 | sd2k |
| [grafana/mcp-grafana#1524](https://github.com/grafana/mcp-grafana/pull/1524) fix(run_panel_query): round $__interval and $__auto like Grafana | 2026-11-10 | sd2k |
| [grafana/mcp-grafana#1522](https://github.com/grafana/mcp-grafana/pull/1522) fix(dashboard): keep macro-like variable values literal | 2026-11-10 | sd2k |
| [vllm-project/semantic-router#4022](https://github.com/vllm-project/semantic-router/pull/4022) [Feature] Define one versioned selector objective | 2026-10-31 | mergify |
| [vllm-project/semantic-router#4938](https://github.com/vllm-project/semantic-router/pull/4938) [Feature] Gate RAG and memory retrieval on request and backend capabilities | 2026-10-16 | mergify |
| [shridarpatil/whatomate#598](https://github.com/shridarpatil/whatomate/pull/598) docs: link the community Helm chart from the quickstart | 2026-10-14 | shridarpatil |
| [vllm-project/semantic-router#4298](https://github.com/vllm-project/semantic-router/pull/4298) [Bug] Reject bodyless inference requests at the header stage | 2026-10-09 | mergify |
| [Tencent/WeKnora#3722](https://github.com/Tencent/WeKnora/pull/3722) fix(storage): use virtual-hosted addressing for Tencent COS through the S3 driver | 2026-10-07 | lyingbug |
| [vllm-project/semantic-router#4533](https://github.com/vllm-project/semantic-router/pull/4533) [Feature] Add a locked uv environment for the intent classifier LoRA scripts | 2026-10-07 | mergify |
| [vllm-project/semantic-router#4577](https://github.com/vllm-project/semantic-router/pull/4577) [Feature] Add a locked uv environment for the PII LoRA scripts | 2026-10-06 | mergify |
| [vllm-project/semantic-router#4576](https://github.com/vllm-project/semantic-router/pull/4576) [Feature] Add a locked uv environment for the fact-check LoRA scripts | 2026-10-06 | mergify |
| [BerriAI/litellm#44160](https://github.com/BerriAI/litellm/pull/44160) feat(scaleway): add rerank support | 2026-10-03 | krrish-berri-2 |
| [vllm-project/semantic-router#4450](https://github.com/vllm-project/semantic-router/pull/4450) [Feature] Add a locked uv environment for the model_eval scripts | 2026-10-03 | Xunzhuo |
| [vllm-project/aibrix#2885](https://github.com/vllm-project/aibrix/pull/2885) [Bug] Drop pool policy activity records of pods that stopped reporting | 2026-10-01 | varungup90 |
| [vllm-project/aibrix#2884](https://github.com/vllm-project/aibrix/pull/2884) [Bug] Scale KPA on the total load, not the per-pod mean | 2026-10-01 | varungup90 |
| [actions/actions-runner-controller#4688](https://github.com/actions/actions-runner-controller/pull/4688) Release AutoscalingRunnerSet deletion when the GitHub config secret is gone | 2026-09-30 | nikola-jokic |
| [vllm-project/semantic-router#4324](https://github.com/vllm-project/semantic-router/pull/4324) [Bug] Budget context compression in the engine's own token unit | 2026-09-30 | mergify |
| [BerriAI/litellm#43553](https://github.com/BerriAI/litellm/pull/43553) fix(otel): send cache and reasoning tokens in langfuse usage_details | 2026-09-29 | krrish-berri-2 |
| [shridarpatil/whatomate#584](https://github.com/shridarpatil/whatomate/pull/584) perf(contacts): load unread counts for a contact page in one query | 2026-09-29 | shridarpatil |
| [element-hq/synapse#20274](https://github.com/element-hq/synapse/pull/20274) Fix 500 error when user-interactive auth requests send a null or non-object `auth` | 2026-09-28 | devonh |
| [element-hq/synapse#20241](https://github.com/element-hq/synapse/pull/20241) fix: reject user creation via the admin API when delegating to MAS | 2026-09-28 | anoadragon453 |
| [vllm-project/aibrix#2820](https://github.com/vllm-project/aibrix/pull/2820) [Bug] Chain each block of a multi-block BlockStored event from its predecessor | 2026-09-28 | varungup90 |
| [grafana/mcp-grafana#1249](https://github.com/grafana/mcp-grafana/pull/1249) fix(auth): ignore unsubstituted MCPB user_config placeholders in env | 2026-09-27 | sd2k |
| [vllm-project/semantic-router#4203](https://github.com/vllm-project/semantic-router/pull/4203) [Feature] Configure streamed_body through the SemanticRouter CRD | 2026-09-26 | Xunzhuo |
| [vllm-project/aibrix#2735](https://github.com/vllm-project/aibrix/pull/2735) [Bug] Purge a pod's prefix cache when the engine sleep-state metric shows it went to sleep | 2026-09-25 | varungup90 |
| [Tencent/WeKnora#3460](https://github.com/Tencent/WeKnora/pull/3460) fix(knowledge): stop synthesizing never-run stages as failed | 2026-09-22 | lyingbug |
| [vllm-project/semantic-router#3999](https://github.com/vllm-project/semantic-router/pull/3999) feat(training): add query-outcome snapshots and query-level splitting | 2026-09-21 | mergify |
| [Tencent/WeKnora#3433](https://github.com/Tencent/WeKnora/pull/3433) test(im): close the lifecycle test database and keep its name unique | 2026-09-20 | lyingbug |
| [vllm-project/semantic-router#2784](https://github.com/vllm-project/semantic-router/pull/2784) fix(cli): forward the api keys a config actually names | 2026-08-09 | mergify |
| [vllm-project/semantic-router#2776](https://github.com/vllm-project/semantic-router/pull/2776) test(config): unfence the apiserver doc needles so a table is not a failure | 2026-08-05 | mergify |
| [vllm-project/semantic-router#2769](https://github.com/vllm-project/semantic-router/pull/2769) config: honour enabled on the domain and PII classifiers | 2026-08-05 | mergify |

## Closed without merging (21)

| PR | Notes |
|---|---|
| [BerriAI/litellm#44084](https://github.com/BerriAI/litellm/pull/44084) perf(router): read cooldown state only for the request's candidate deployments |  |
| [BerriAI/litellm#44079](https://github.com/BerriAI/litellm/pull/44079) fix(anthropic): emit one tool_use block per call when a chunk carries several |  |
| [BerriAI/litellm#43729](https://github.com/BerriAI/litellm/pull/43729) test(interactions): follow Google's redesigned Interactions OpenAPI spec | Repairs a test that fails on many litellm PRs since Google changed its API spec. |
| [BerriAI/litellm#40712](https://github.com/BerriAI/litellm/pull/40712) fix: record vertex_location on the generate_content path so cost uses the configured region | The red check comes from Google changing an API spec. The fix is BerriAI/litellm#43729. |
| [Tencent/WeKnora#3415](https://github.com/Tencent/WeKnora/pull/3415) test(im): give each lifecycle test its own sqlite database |  |
| [The-PR-Agent/pr-agent#3501](https://github.com/The-PR-Agent/pr-agent/pull/3501) feat(litellm): allow declaring adaptive-thinking models by id |  |
| [grafana/pyroscope#6090](https://github.com/grafana/pyroscope/pull/6090) fix(store-gateway): close blocks that have been idle |  |
| [ollama/ollama#17543](https://github.com/ollama/ollama/pull/17543) server: warn when embedding input is truncated |  |
| [shridarpatil/whatomate#591](https://github.com/shridarpatil/whatomate/pull/591) feat(deploy): add a Helm chart |  |
| [vllm-project/semantic-router#9132](https://github.com/vllm-project/semantic-router/pull/9132) [Bug] Keep a Kubernetes profile's observability flags on a default vllm-sr serve |  |
| [vllm-project/semantic-router#8831](https://github.com/vllm-project/semantic-router/pull/8831) [Bug] Reject mounts at /app/config-live when Helm live reload is on |  |
| [vllm-project/semantic-router#5305](https://github.com/vllm-project/semantic-router/pull/5305) [Feature] Pin selector features in a content-addressed snapshot and stop stale embedding-cache reuse |  |
| [vllm-project/semantic-router#4483](https://github.com/vllm-project/semantic-router/pull/4483) [Feature] Report KMeans held-out results against the shared baselines |  |
| [vllm-project/semantic-router#4452](https://github.com/vllm-project/semantic-router/pull/4452) [Feature] Evaluate selectors on the held-out split against baselines and the oracle |  |
| [vllm-project/semantic-router#4351](https://github.com/vllm-project/semantic-router/pull/4351) [Feature] Load KMeans v2 artifacts natively and pick the best eligible candidate | Slice 2 of 3 for #3665 (native loader). Draft, stacked on #4349. |
| [vllm-project/semantic-router#4349](https://github.com/vllm-project/semantic-router/pull/4349) [Feature] Fit KMeans selectors on unique queries with a v2 artifact contract | Slice 1 of 3 for #3665 (Python trainer). Stacked on #4022. |
| [vllm-project/semantic-router#4299](https://github.com/vllm-project/semantic-router/pull/4299) [Feature] Add extraContainers to the semantic-router Helm chart | Blocked until the linked issue #3794 is accepted. |
| [vllm-project/semantic-router#3847](https://github.com/vllm-project/semantic-router/pull/3847) [Bug] Run static global validators on Kubernetes startup, not just after CRD merge |  |
| [vllm-project/semantic-router#3814](https://github.com/vllm-project/semantic-router/pull/3814) [Bug] Let the config write API patch the ConfigMap directly on Kubernetes | Absorbed by a maintainer's PR (#4125). |
| [vllm-project/semantic-router#3632](https://github.com/vllm-project/semantic-router/pull/3632) [Bug] Update the catalog inventory assertion to the 20 added evaluations |  |
| [vllm-project/semantic-router#3617](https://github.com/vllm-project/semantic-router/pull/3617) [Security] Block SSRF in dashboard outbound fetches with one shared policy | Absorbed by a maintainer's PR (#4125). |
