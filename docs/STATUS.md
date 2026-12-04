# STATUS — estado medido do KofCloud

 retrato honesto em 2026-11-04: o que esta verde, como provar, o que falta.
 Nada aqui e aspiracional — cada linha tem prova executavel.

## Estado

| Area | Estado | Prova |
|---|---|---|
| Fases 1–3 (tunel, publish, hostname) | ✅ verde | `e2e_test.kf` |
| Health HTTP com prazo (DEGRADED real) | ✅ verde | `health_test.kf` |
| Fase 4 (multi-servico + limites) | ✅ verde | `e2e_multiservice_test.kf`, `limits_test.kf` |
| Fase 5 (AUTHENTICATED kfs_ + revoke + token-list + TTL) | ✅ verde | `service_token_test.kf` (15), `e2e_authenticated_test.kf` |
| Fase 6 slice 1 (dominio proprio) | ✅ verde | `domains_test.kf` (sem TLS/SNI — externo; `domain verify --tls-cert` julga o PEM localmente) |
| Observabilidade (3 slices) | ✅ verde | `metrics_test.kf`, `agent_metrics_test.kf` |
| Enquadramento HTTP no Edge | ✅ verde | `framing_test.kf` (15: Long, 400 KCF118/119/132/133, 1xx, query, hop-by-hop nos dois sentidos, chunked, status sem corpo, CL da resposta, upstream inválido, corpo relayado fatiado, 512 KiB em blocos byte-exato) |
| Abuse prevention (2 slices) | ✅ verde | `ratelimit_test.kf`, `abuse_test.kf` |
| Debitos de limites (frame, idle, conns) | ✅ verde | `frames_test.kf`, `idle_test.kf`, `conns_test.kf` |
| Fase 7 slices 1–4 (deploy, --check, daemon, doctor) | ✅ verde | `deploy_test.kf`, `daemon_test.kf`, `doctor_test.kf` |
| Presença real do túnel | ✅ verde | `presence_test.kf` (1), `hosts_test.kf` (bodyContainsId) |
| Hot-reload + handshake por stream | ✅ verde (debito quitado) | `reload_test.kf`, `protocol_test.kf` |
| Fase 7 slice 5 parcial (build/artefato locais) | ✅ verde | `deploy_test.kf` (passos locais: build antes do publish, artifact fail-fast + aviso; sem artefato transferível) |
| Fase 12 slice 1 (painel somente-leitura) | ✅ verde | `panel_test.kf` (3: HTML sem token, serve com `--panel`, 404 sem a flag) |
| TLS/SNI no Edge, ACME | ⏳ externo por desenho | `12-tls.md` |

## Como provar (uma sessao)

```bash
export PATH=/home/mel/tools/jdk-25/bin:$PATH
KOF=/home/mel/Kof4j/kof-cli/target/kof-cli-0.6.3.jar
java -jar $KOF test --target jvm --timeout 150   # 73 suites, 0 falhas
java -jar $KOF build --output /tmp/kofcloud-check # compila sem erro
```

Toolchain exigido: CLI **0.6.3** + **JDK 25** (o `kof` 0.5.0-beta do PATH nao
entende as duas raizes de `kof.toml`; o java 21 nao abre o CLI novo).
Ver `13-kof-apis.md` e `14-modules.md`.

## Marcadores por area (goldens)

Cada suite imprime `PASS <nome>` por teste e `0 failed of N tests` no fim;
o run total imprime `73 passed, 0 failed`. Falha = nome do teste + assert
+ abort sem cleanup (listeners presos ate o `--timeout` matar — ver
`15-tests.md` sobre sentinelas).

| Suite | Arquivo | Testes |
|---|---|---|
| framing/bytes/protocolo/sessao/OPENED | `tests/protocol_test.kf` | 16 |
| hostnames/exposicao/texto/log/loopback/status/publish/ttl/serve/flag/dup/extra/zero/domain-list/custom-for/service-name-match/login-trim/serve-state/serve-waf/serve-tls/audit-sbom/host-normalize/u-matrix/u-counts/prova-counts/limits-docs/lacunas-docs/http-tls-policy/hint-coverage | `tests/hosts_test.kf` | 38 |
| identidade/cifra/tokens | `tests/identity_test.kf` | 6 |
| forca bruta no login (F5) | `tests/login_limit_test.kf` | 3 |
| vocabulario fechado do status (F5) | `tests/status_report_test.kf` | 2 |
| backoff + drift de Edge + retry offline + dica de credencial recusada | `tests/backoff_test.kf` | 6 |
| registry + dica de caixa (serviço e device) e domínios no `status` | `tests/registry_test.kf` | 16 |
| limites + varredura + push de SERVICES + trava de citação + família em fonte única | `tests/limits_test.kf` | 11 |
| service token | `tests/service_token_test.kf` | 15 |
| erros R6 + credencial trocada (kfs_ como token/chave) | `tests/errors_test.kf` | 13 |
| dominios (+ certificado x hostname) | `tests/domains_test.kf` | 18 |
| metricas | `tests/metrics_test.kf` | 14 |
| rate limit | `tests/ratelimit_test.kf` | 2 |
| agent metrics | `tests/agent_metrics_test.kf` | 3 |
| abuso | `tests/abuse_test.kf` | 5 |
| frames | `tests/frames_test.kf` | 4 |
| idle + shutdown limpo do Edge | `tests/idle_test.kf` | 5 |
| conexoes | `tests/conns_test.kf` | 2 |
| deploy + scan | `tests/deploy_test.kf` | 18 |
| daemon | `tests/daemon_test.kf` | 14 |
| doctor | `tests/doctor_test.kf` | 17 |
| hot-reload | `tests/reload_test.kf` | 1 |
| control plane | `tests/control_test.kf` | 6 |
| presenca | `tests/presence_test.kf` | 1 |
| e2e | `tests/e2e_test.kf` | 1 |
| e2e multiservico | `tests/e2e_multiservice_test.kf` | 1 |
| e2e autenticado | `tests/e2e_authenticated_test.kf` | 1 |
| eventos do agent | `tests/agent_events_test.kf` | 6 |
| teto de corpo (WAF) | `tests/waf_body_test.kf` | 2 |
| detectar WAF + corpo + headers + encoded + allowlist (matcher) | `tests/waf_detect_test.kf` | 8 |
| timeout de upstream (WAF) | `tests/waf_timeout_test.kf` | 2 |
| allowlist WAF (Fase 10 slice 3) | `tests/waf_allow_test.kf` | 5 |
| painel somente-leitura | `tests/panel_test.kf` | 3 |
| rotacao de kfs_ (Fase 19 s3) | `tests/rotate_test.kf` | 6 |
| `security.txt` + `SECURITY.md` (Fase 19 s1 parcial) | `tests/security_test.kf` | 4 |
| incidentes (Fase 17 s1 + platô + template pós-mortem s3) | `tests/incidents_test.kf` | 24 |
| contenção (Fase 17 s2) | `tests/freeze_test.kf` | 17 |
| status page (Fase 17 s3 parcial) | `tests/status_page_test.kf` | 6 |
| publish com allowlist pela CLI (F10 s3) | `tests/publish_allow_test.kf` | 4 |
| webhook de incidentes (F17 s3) + extração de host de URL | `tests/webhook_test.kf` | 12 |
| cadeia de auditoria (F19 s4) + instante legivel | `tests/audit_chain_test.kf` | 22 |
| scan de ambiente, PEM, dependências, aviso de caixa e --summary (F19 s2/F7) | `tests/scan_extra_test.kf` | 8 |
| higiene de credenciais (F19 s2) | `tests/token_hygiene_test.kf` | 5 |
| painel de gestão completa (F12 s2) + webhook, diagnóstico, onboarding, fluxo guiado, contenção, recusa de alvo inexistente, aviso de clique sem efeito, URL de webhook e coluna tunel (F12 s2/s3) | `tests/panel_actions_test.kf` | 25 |
| ranking de Edges (F14 s2) | `tests/edge_select_test.kf` | 5 |
| porta do Edge sem wrap (F14 s2) | `tests/edge_select_test.kf` + `tests/webhook_test.kf` | +13 asserts |
| carga explícita + migrate (F16 s1) | `tests/migrate_test.kf` | 5 |
| readiness + fail-closed + divergência no disco (F16 s3) | `tests/readiness_test.kf` | 4 |
| falha de bind visível do serve (F16 s3) | `tests/serve_bind_test.kf` | 3 |
| leitura de métricas pela CLI (+ `--limits`) | `tests/metrics_cmd_test.kf` | 2 |
| listagens em `--json` (CI) | `tests/json_output_test.kf` | 2 |
| teto de corpo por rota (F10 s2) | `tests/route_cap_test.kf` | 2 |
| percentis de latência (F14 s1) | `tests/percentile_test.kf` | 3 |
| relatório de controles (F19 s4) | `tests/controls_doc_test.kf` | 4 |
| credencial da conta com ciclo de vida (F19 s3) | `tests/account_token_test.kf` | 11 |
| health HTTP com prazo (F4) | `tests/health_test.kf` | 5 |
| teto de resposta + cabeçalho + leitura (F14 s3 parcial) | `tests/relay_limit_test.kf` | 4 |
| profundidade de fila por stream (F4) | `tests/queue_depth_test.kf` | 3 |
| teto de conexões públicas (F4) | `tests/conn_limit_test.kf` | 2 |
| enquadramento HTTP nos dois sentidos (F10/F14) | `tests/framing_test.kf` | 15 |
| presença no `device list` (F4) | `tests/device_presence_test.kf` | 5 |
| origem do serviço + presença no `service status` + nota do device (F4) | `tests/service_device_test.kf` | 7 |
| PEM visível no `service status` (F9 s3) | `tests/status_cert_test.kf` | 3 |
| erro do login com cadastro implícito (F5) | `tests/login_error_test.kf` | 2 |
| flags com valor, booleanas sem duplicação, posicional sobrando e guarda do `device revoke` (CLI) | `tests/value_flags_test.kf` | 5 |
| eventos do Edge (`logs --edge`, abertura com device) | `tests/edge_events_test.kf` | 6 |
| SERVICES empurrado (F14 s3, aviso no push ilegível) | `tests/services_push_test.kf` | 2 |
| deploy --watch (F13 s3 parcial) | `tests/deploy_watch_test.kf` | 5 |
| uso por conta + ciclo de billing (F18 s4) | `tests/usage_test.kf` | 6 |
| segredos de fonte externa (F18 s5) | `tests/secrets_test.kf` | 6 |
| push do uso para billing (F18 s4) | `tests/usage_push_test.kf` | 4 |
| provedor DNS por comando (F18 s1) | `tests/dns_cmd_test.kf` | 6 |
| aviso de PEM vencido × expirando (F9 s3) | `tests/serve_tls_expired_test.kf` | 3 |
| backup automático do estado (F16 s1) | `tests/backup_dir_test.kf` | 3 |

Total: 531 testes. Ver `15-tests.md` para a matriz.

## Desempenho medido

Regra do plano: nenhuma otimização sem número antes/depois. Medições no mesmo
processo (`kof run --target jvm`), payload ASCII de 100 KiB.

| Caminho | Antes | Depois | Nota |
|---|---|---|---|
| base64 do relay (`bytesToBase64`) | ~1137 ms | ~46 ms (~25×) | F14 s3: tabela RFC 4648 própria + `String.concat` em blocos; saída byte-exata (antes o stdlib inflava byte ≥ 0x80 via UTF-8) |
| base64 512 KiB (encode/decode) | (projetado ~28 s) | 331 ms / 61 ms | confirma linearidade |
| acumulação do pedido no Edge (1 MiB em blocos de 8 KiB) | ~4815 ms | ~16 ms (~300×) | F14 s3: `bytesGrown` com folga em vez de `bytesConcat(acc, chunk)` a cada bloco |
| upload de 512 KiB pelo túnel (leitura + WAF + relay) | ~22,4 s | ~0,7 s | F14 s3: `bytesToString` linear + `wafBodyPrefix` (antes o corpo inteiro virava String para o WAF descartar >64 KiB) |

