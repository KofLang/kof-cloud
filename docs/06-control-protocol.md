# Control Protocol (Agent ↔ Control Plane)

Transporte: HTTP/1.1. Corpo: JSON. Autenticação: header **`X-KofCloud-Token:
<token>`** (comparado com `security.constantTimeEquals`).

> Por que não `Authorization: Bearer`: o runtime do Kof (`web.app()`) reserva
> `Authorization` para Bearer JWT e devolve **401 antes do handler** para
> qualquer Authorization que não seja um JWT válido (medido em
> `JvmRuntimeWebDispatch`). Como os tokens do KofCloud são opacos, o control
> plane usa um header próprio. O Edge público, que tem parser HTTP próprio,
> aceita `Authorization: Bearer` normalmente para serviços AUTHENTICATED.
> Ver `13-kof-apis.md` L8.

Base: `http://<control-host>/v1`

## Endpoints

| Método | Rota | Auth | Descrição |
|---|---|---|---|
| `POST` | `/v1/accounts` | — | cria conta `{handle,email}` → `{accountId,handle,token}` |
| `POST` | `/v1/login` | — | `{handle,password}` → `{accountId,handle,token}`; teto de tentativas **por handle** (`kofcloud.limits.loginAttempts`, default 10 / `loginWindowMs` 60 s) → `429 KCF134` + `retryAfterSec` antes de verificar a senha; acerto reseta a janela |
| `POST` | `/v1/devices` | conta | registra dispositivo `{name,publicKey}` → `{deviceId}` |
| `GET` | `/v1/devices` | conta | lista dispositivos |
| `POST` | `/v1/devices/revoke` | conta | `{deviceId}` → `{revoked:true}` |
| `POST` | `/v1/devices/suspend` | conta | `{deviceId}` → `{suspended:true}` (túnel recusado, nada removido); device `REVOKED` → `409 KCF023` (revogar é terminal) |
| `POST` | `/v1/devices/unsuspend` | conta | `{deviceId}` → `{suspended:false}`; device `REVOKED` → `409 KCF023` (não ressuscita; re-registre para voltar) |
| `POST` | `/v1/services` | conta | publica `{deviceId,name,localAddress,localPort,protocol,exposure}` → `{service}`; republicar no mesmo device atualiza a config mutável; device revogado → `409 KCF023` (suspenso é aceito) |
| `GET` | `/v1/services` | conta | lista serviços |
| `POST` | `/v1/services/token` | conta | emite credencial `kfs_` do serviço `{serviceId}` (+ `ttlHours` opcional, horas) → `{token,serviceId,ttlHours?}` (TTL inválido = 400 `KCF062`) |
| `POST` | `/v1/services/tokens` | conta | inventário do serviço `{serviceId}` → `[{serviceId,id,createdAt}]` (id = 8 hex do hash; nunca o valor `kfs_`; 404 opaco se alheio/inexistente) |
| `POST` | `/v1/services/token/revoke` | conta | revoga UMA credencial `{serviceId,token}` (`token` = `kfs_` completo ou id curto único) → `{revoked:true}` (404 opaco se alheio/inexistente; 409 `KCF063` se o id casa com 2+) |
| `GET` | `/v1/tokens` | conta | inventário das credenciais **da conta** (`kfc_`) → `[{id,createdAt,expiresAt?}]` (id = 8 hex do hash; nunca o valor; expiradas não aparecem) |
| `POST` | `/v1/tokens/revoke` | conta | revoga UMA credencial da conta `{token}` (`kfc_` completo ou id curto único) → `{revoked:true}` (409 `KCF063` se o id casa com 2+; 404 `KCF064` opaco se não existe nesta conta) |
| `POST` | `/v1/tokens/rotate` | conta | rotação com overlap `{ttlHours?}` → `{token,revoked,pending}` (a nova é devolvida **uma vez**; as antigas só caem depois do TTL; `ttlHours` ≤ 0 → 400 `KCF062`) |
| `POST` | `/v1/tokens/rotation` | conta | `{pending}` = quantas credenciais da conta ainda valem (a nova incluída) |
| `POST` | `/v1/tokens/prune` | conta | revoga as credenciais da conta **menos a da sessão atual** → `{revoked,kept}` (cada `login` emite token novo sem revogar o anterior; sem TTL o inventário cresceria a cada entrada) |
| `POST` | `/v1/services/remove` | conta | `{serviceId}` |
| `POST` | `/v1/services/suspend` | conta | `{serviceId}` → `{suspended:true}` (sai da rota, nada removido) |
| `POST` | `/v1/services/unsuspend` | conta | `{serviceId}` → `{suspended:false}` |
| `POST` | `/v1/freeze` | conta | contenção reversível `{target:service\|device,id}` → `{frozen,revoked,incidentId}` (sem id → 400 `KCF126`; alvo fora de service/device → 400 `KCF127`; alheio/inexistente → 404 `KCF128` opaco) |
| `POST` | `/v1/unfreeze` | conta | `{target,id}` → `{frozen:0,restored}` — restaura o status anterior de um alvo **congelado** (alheio/inexistente → 404 `KCF128` opaco; alvo que não estava congelado → 409 `KCF141` e o status fica intocado, inclusive uma suspensão deliberada) |
| `POST` | `/v1/incidents` | conta | lista incidentes da conta + globais (resolve com `{resolveId}`; alheio → 404 `KCF125` opaco; `all:true` = só globais). Cada item vem com `id`, `kind`, `baseKind` (aditivo: sem o sufixo `_reopened`), `severity`, `accountId`, `summary`, `openedAt`, `resolvedAt`. Reincidência depois de resolvido e fora da janela do platô abre `<baseKind>_reopened` com severidade `CRIT` |
| `GET` | `/v1/audit` | conta | últimos eventos da conta (anel de 100, só metadados) |
| `POST` | `/v1/services/status` | conta | `{serviceId,status}` (health reportado pelo Agent); status fora de `ONLINE`/`OFFLINE`/`DEGRADED`/`UNKNOWN` → `400 KCF048` (e `SUSPENDED` nunca é reportável: suspender é ação do operador) |
| `POST` | `/v1/heartbeat` | dispositivo | `{deviceId}` → `{ok:true, serverTime}` |
| `POST` | `/v1/connect` | conta | `{deviceId}` → `{edgeHost,edgePort,heartbeatMs,services,edges}` (todos os inteiros e listas viajam como **string JSON**, porque o Agent decodifica `Map<String,String>`; `edges` é a lista de candidatos `host:porta` para o ranking) |
| `GET` | `/v1/presence` | conta | devices DA CONTA com túnel vivo neste Edge → `["<deviceId>", ...]` (vazio = offline, não erro; 401 sem token; nada de terceiros vaza) |
| `GET` | `/v1/domains` | conta | domínios/hostnames da conta (wildcard + serviços + próprios; cada entrada com `status` — vazio exceto no custom PENDING/VERIFIED; o custom carrega `service` com o nome do vinculado, vazio se órfão) |
| `POST` | `/v1/domains` | conta | registra domínio próprio `{hostname,service}` → `{hostname,status,instruction,verifiedAt}` (PENDING + CNAME; `verifiedAt` vazio até verificar); nome de serviço ambíguo no estado legado (mesmo nome em 2 devices) → `409 KCF140`, nada é registrado |
| `POST` | `/v1/domains/verify` | conta | `{hostname}` → `{hostname,status,instruction,verifiedAt}` (verifica o DNS e ativa a rota; os 4 campos casam com o `DomainStatus` da CLI — decode tipado exige todos presentes, JSN004) |
| `POST` | `/v1/domains/remove` | conta | `{hostname}` → `{removed:true}` |
| `GET` | `/v1/audit/verify` | conta | verifica a cadeia de hash da trilha da conta → `{ok,brokenAt,events}` (cadeia **por conta**: o anel é global, mas cada evento encadeia com o anterior da mesma conta) |
| `POST` | `/v1/services/rotate` | conta | rotação com overlap `{serviceId,ttlHours?,prune?}` → `{token,revoked,pending}` (a nova é devolvida **uma vez**; as antigas só caem depois do TTL; `ttlHours` inválido → 400 `KCF062`) |
| `POST` | `/v1/services/rotation` | conta | `{serviceId}` → `{serviceId,pending}` = quantas credenciais do serviço ainda valem (1 = só a atual) |
| `POST` | `/v1/services/token-hygiene` | conta | serviços da conta com `kfs_` válidos **sem expiração** → `{services,count}` (só leitura; a ação recomendada é `service rotate --ttl`) |
| `POST` | `/v1/webhook` | conta | webhook de incidentes `{action:set\|show\|remove\|test, url?, secret?}` → config sem o segredo (`secretHint`); `set` valida URL/segredo (400 `KCF129`) **e barra host de rede interna** (169.254.x metadata, 10/8, 172.16/12, 192.168/16, `.local` — IP literal ou resolvido; loopback fora por desenho), `remove`/`test` sem config → 404 `KCF130` |
| `GET` | `/v1/health` | — | liveness **e readiness** do control plane: `200` `{ok,ready,service,version,state}` com `state` = `ok`\|`absent` (primeiro boot); `503` com `ok:false`/`ready:false`/`state:corrupt` quando o arquivo de estado existe e não decodifica (o `serve` também recusa subir nesse caso), ou `state:drifted` quando o arquivo mudou desde a carga (outro processo serve o mesmo `--state`; corrupção tem precedência) |
| `GET` | `/v1/metrics` | — | export Prometheus (`observability.metrics()`): contadores do control plane + Edge (mesmo processo no `serve`); sem auth, só agregados |
| `GET` | `/v1/limits` | — | limites efetivos do processo: `{"limits":[{"key":"kofcloud.limits.<nome>","value":N},…]}` com o valor que o código aplica (config/env + recuo seguro), 21 tetos (capacidade, fila, frame, idle, rate limit, corpo/resposta, WAF, anéis, login); sem auth, nenhum dado de conta/serviço |

## Exemplos

Criar conta:

```
POST /v1/accounts
{"handle":"mel","email":"mel@example.com"}

201 {"accountId":"...","handle":"mel","token":"kfc_..."}
```

Publicar serviço:

```
POST /v1/services
X-KofCloud-Token: kfc_...
{"deviceId":"...","name":"site","localAddress":"127.0.0.1",
 "localPort":8080,"protocol":"http","exposure":"PUBLIC"}

201 {"id":"...","hostname":"site.mel.kofcloud.io","status":"UNKNOWN", ...}
```

Emitir credencial de serviço (AUTHENTICATED):

```
POST /v1/services/token
X-KofCloud-Token: kfc_...
{"serviceId":"..."}

200 {"token":"kfs_...","serviceId":"..."}

Com expiracao (`--ttl 24` = 1 dia na CLI; sem flag, sem expiracao):

```
POST /v1/services/token
X-KofCloud-Token: kfc_...
{"serviceId":"...","ttlHours":"24"}

200 {"token":"kfs_...","serviceId":"...","ttlHours":"24"}
```

Expirado nao autoriza (401, como revogado) e some do inventario na
proxima validacao (poda preguicosa). TTL zero/lixo = `400 KCF062`.

Inventario (saber o que revogar sem expor valores — o `kfs_` em claro so
existe no instante da emissao):

```
POST /v1/services/tokens
X-KofCloud-Token: kfc_...
{"serviceId":"..."}

200 [{"serviceId":"...","id":"a1b2c3d4","createdAt":"..."}]

(`expiresAt` aparece quando a credencial tem TTL.)
```

Revogar UMA credencial (`kfs_` vazou): o corpo leva o `serviceId` (dono) +
o proprio token a revogar. Inexistente, de outro servico ou de outra conta:
mesmo `404` opaco (nunca confirma nem nega token alheio).

```
POST /v1/services/token/revoke
X-KofCloud-Token: kfc_...
{"serviceId":"...","token":"kfs_..."}

200 {"revoked":true}
```

O `token` aceita o `kfs_` completo OU o id curto do inventario
(quando unico no servico — sem precisar do valor, que so existe na
emissao). Id curto que casa com 2+ credenciais: `409 KCF063`
(pede o `kfs_` completo; nada e revogado).

Registrar domínio próprio (Fase 6, slice 1):

```
POST /v1/domains
X-KofCloud-Token: kfc_...
{"hostname":"api.example.com","service":"site"}

200 {"hostname":"api.example.com","status":"PENDING",
     "instruction":"CNAME api.example.com -> site.mel.kofcloud.io",
     "verifiedAt":""}
```

Verificar (o operador cria o CNAME e chama):

```
POST /v1/domains/verify
X-KofCloud-Token: kfc_...
{"hostname":"api.example.com"}

200 {"hostname":"api.example.com","status":"VERIFIED",
     "instruction":"CNAME api.example.com -> site.mel.kofcloud.io",
     "verifiedAt":"..."}
```

`connect` (o Agent pede o ponto de entrada do Edge):
```
POST /v1/connect
X-KofCloud-Token: kfc_...
{"deviceId":"..."}

200 {"edgeHost":"127.0.0.1","edgePort":"7000","heartbeatMs":"15000",
     "services":"[{\"name\":\"site\", ...}]","edges":"[\"127.0.0.1:7000\"]"}

(`edgePort`, `heartbeatMs`, `services` e `edges` chegam como STRING com JSON
dentro: o Agent faz `json.decode<Map<String,String>>` e decodifica cada um.
Não há `tunnelToken`: a autenticação do túnel é o `kfc_` no frame `HELLO`,
validado pelo Edge por `constantTimeEquals` sobre o hash — um segundo token
para o mesmo fim nunca foi emitido.)
```

Presença real do túnel (o Edge espelha bind/unbind num mapa do Registry, não
persistido; filtrado por conta — inexistente/alheio nunca aparece):

```
GET /v1/presence
X-KofCloud-Token: kfc_...

200 ["<deviceId>", ...]
```

Sem túnel a lista vem vazia (ausência, não erro). `kof cloud status` mostra
`Tunel: ONLINE/OFFLINE` confirmado pelo Edge e o `doctor` checa a camada do
túnel antes dos serviços (roda também sem `kofcloud.json`).

Uso da conta (o Edge acumula `requests`/`bytes` dos pedidos **roteados** —
a conta vem do serviço, nunca do cliente; recusas de plataforma não são uso;
persistido no estado):

```
GET `/v1/usage`
X-KofCloud-Token: kfc_...

200 {"requests":"N","bytesIn":"N","bytesOut":"N"}
```

Escopo do token: a conta alheia não existe para o fio (os zeros dela nunca
aparecem). `kof cloud usage` imprime o mesmo fio — é a matéria-prima do
billing externo (F18 s4).

Ciclo de billing — o export fecha a janela (lê e **zera**; cada export cobre
exatamente uma janela, idempotente, com rastro `usage.export` na trilha):

```
POST `/v1/usage/export`
X-KofCloud-Token: kfc_...

200 {"requests":"N","bytesIn":"N","bytesOut":"N","periodEnd":"<epoch-ms>"}
```

O reset do export persiste na hora (o `usageSnapshot` grava junto com o
zeramento) — um restart recarrega a janela já fechada e o export repetido
devolve zeros, sem re-faturar. Resta a honestidade do ACÚMULO: um crash
entre os `noteUsage` e o próximo `save()` de mutação perde o intervalo sem
mutação (nunca duplica) — o consumidor trata a lacuna como atraso de
contagem, não como janela em aberto.

## Erros

Todo erro viaja como `{"error":"KCFnnn: texto"}` — códigos estáveis (R6, como
o kof-share): nunca são removidos nem renumerados, só adicionados. A CLI
traduz para `Hint:` humana (`errHint` em `model/Errors.kf`).

| HTTP | Corpo | Quando |
|---|---|---|
| `400` | `KCF001` invalid handle | handle fora do formato |
| `400` | `KCF005` password too short | senha curta |
| `400` | `KCF020` name/publicKey | registro de device sem campos |
| `400` | `KCF040` invalid service name | nome de serviço fora do formato |
| `400` | `KCF043` localPort fora de 1-65535 | publish sem porta ou com porta > 65535 |
| `400` | `KCF044` serviceId required | endpoint sem serviceId |
| `400` | `KCF045` exposure inválida | publish com exposure fora de PUBLIC/AUTHENTICATED/PRIVATE |
| `400` | `KCF046` protocol inválido | publish com protocol fora de `http` (MVP: só HTTP/1.1 pelo túnel) |
| `400` | `KCF047` address fora de loopback | publish com localAddress fora de 127.0.0.1/localhost/::1 (anti-SSRF) |
| `409` | `KCF139` service name already used by another device | publish com nome já usado por **outro** device da conta: o hostname `<nome>.<handle>` seria o mesmo e o roteamento casaria o primeiro. Antes o publish devolvia `200` com o serviço do outro device e nada era publicado |
| `409` | `KCF023` device is revoked | suspend/unsuspend (e publish) sobre dispositivo revogado: revogar é terminal, e a rota/serviço não pode voltar sem registro novo |
| `409` | `KCF141` target is not frozen | unfreeze de alvo que não passou por freeze: não há status anterior para restaurar. Antes gravava `UNKNOWN`/`ACTIVE` e apagava uma suspensão deliberada do operador |
| `409` | `KCF140` service name is ambiguous | comando por nome (`domain add --service`) num estado legado com o mesmo nome em 2 devices: recusa em vez de escolher o primeiro (o domínio apontaria para a máquina errada) |
| `401` | `KCF003` invalid credentials | conta/senha não conferem (opaco: conta inexistente responde igual) |
| `401` | `KCF004` unauthorized | token da conta ausente/inválido |
| `404` | `KCF021` device not found | device inexistente **ou de outra conta** (opaco por desenho) |
| `404` | `KCF041` service not found | serviço inexistente **ou de outra conta** (opaco por desenho) |
| `404` | `KCF122` domain not found | domínio inexistente **ou de outra conta** (opaco por desenho) |
| `400` | `KCF120` invalid custom hostname | hostname fora do formato, IP literal ou zona reservada (`*.kofcloud.io` e o apex `kofcloud.io`) |
| `409` | `KCF121` hostname already registered | hostname já registrado (outra conta ou outro serviço) |
| `409` | `KCF063` ambiguous token id | id curto casa com 2+ credenciais (usar o `kfs_` completo) |
| `409` | `KCF124` does not resolve to this Edge | DNS ainda não aponta para este Edge |
| `409` | `KCF164` hostname resolves outside this Edge | o nome chega ao Edge **e também** a um IPv4 ou IPv6 literal de terceiro (registro antigo/CDN no meio; o IPv6 é comparado pelo valor, aceitando outra grafia e o IPv4 mapeado do Edge): antes bastava "algum endereço é o Edge" e o domínio ficava VERIFIED com parte dos clientes fora da plataforma. Fica PENDING até o registro extra sumir. Precede a faixa KCF120–KCF141 (extensão da Fase 6; `KCF123` continua reservado) |
| `409` | `KCF002` handle taken | handle já em uso |
| `429` | `KCF080` too many active devices | limite `kofcloud.limits.devices` |
| `429` | `KCF081` too many services | limite `kofcloud.limits.services` por dispositivo |
| `404` | `KCF100` no route for host | Edge: host desconhecido **ou** serviço não roteável (PRIVATE — opaco por desenho) |
| `401` | `KCF101` authentication required | Edge: AUTHENTICATED sem credencial `kfs_` válida (+ `WWW-Authenticate: Bearer`) |
| `503` | `KCF102` device not connected | Edge: device sem sessão viva (offline, suspenso/revogado depois do handshake) |
| `503` | `KCF103` service OFFLINE | Edge: serviço publicado mas local sem resposta (health) |
| `502` | `KCF104` tunnel error | Edge: falha no relay (OPEN recusado, túnel caiu no meio) |
| `502` | `KCF105` empty response from service | Edge: upstream respondeu vazio |
| `429` | `KCF106` too many concurrent streams | Edge: `LIMIT_EXCEEDED` no túnel (antes de tocar o Agent) |
| `429` | `KCF107` too many requests | Edge: rate limit por hostname (`Retry-After`; antes de rotear) |
| `429` | `KCF108` too many connections | Edge: sem vaga de relay por serviço (`Retry-After`; antes do OPEN) |
| `403` | `KCF109` blocked by edge protection | Edge: assinatura WAF casou com enforce ligado (`serve --waf=enforce`, via `setWafEnforce(true)` no EdgeState; antes do relay, sem stream, só o nome do padrão na métrica `_waf_denied`) + header `X-KofCloud-WAF: blocked`; no detectar a resposta do relay segue marcada com `X-KofCloud-WAF: would-block` |
| `413` | `KCF110` request body too large | Edge: `Content-Length` declarado acima de `kofcloud.limits.httpBodyBytes` (default 1 MiB); antes do relay, sem stream, métrica `_body_too_large` |
| `400` | `KCF118` invalid or ambiguous request framing | Edge: `Content-Length` duplicado divergente, não numérico/vazio/com sinal, nome fora da forma canônica, ou `Transfer-Encoding`; antes de rotear, métrica `_invalid_framing`. O declarado delimita o corpo repassado (bytes além dele são descartados) |
| `400` | `KCF119` missing or ambiguous Host header | Edge: `Host` ausente, duplicado ou com caractere inválido; antes de rotear, métrica `_invalid_host`. O Edge roteia pelo `Host` e reconstrói o pedido ao serviço local — valores divergentes seriam host-header injection |
| `400` | `KCF132` invalid or ambiguous request line | Edge: linha de requisição fora de `METODO SP PATH SP HTTP/1.x`; antes de rotear, métrica `_invalid_request_line` |
| `400` | `KCF133` invalid header line | Edge: cabeçalho fora de `Nome: valor` (nome com espaço/controle, valor com CR/LF/NUL); antes de rotear, métrica `_invalid_header_line` |
| `400` | `KCF136` HEAD request with body | Edge: `HEAD` com corpo (RFC 9110 §9.3.2 — o cabeçalho descreve o GET, não transporta dados); antes do rate limit e do relay, métrica `_head_with_body` |
| `502` | `KCF131` upstream sent an invalid HTTP response | Edge: o serviço local devolveu bytes sem linha de status válida; recusa com 502 sem repassar/ecoar os bytes; métrica `_invalid_response` |
| `403` | `KCF111` method or path not allowed | Edge: método/path fora da allowlist do serviço (`wafAllowCheck` antes do relay, sem stream; fail-closed só para quem declarou, lista vazia = legado passa) + header `X-KofCloud-WAF: blocked` + métrica `_waf_allow_denied` |
| `504` | `KCF112` upstream did not respond in time | Edge: watchdog do stream sem DATA no prazo (`kofcloud.limits.tunnelIdleMs`); sem bytes → 504, com parcial → entrega o parcial; métrica `_timeout` |
| `400` | `KCF113` invalid allowMethods | publish com `allowMethods` fora do formato (só verbos HTTP em maiúsculas, separados por vírgula; erro de autoria, não publica regra que nunca casaria) |
| `400` | `KCF114` invalid allowPaths | publish com `allowPaths` fora do formato (caminhos absolutos separados por vírgula, ex: `/api/*, /health`; erro de autoria) |
| `400` | `KCF126` freeze target id required | freeze/unfreeze sem `id` do alvo |
| `400` | `KCF127` invalid freeze target | freeze/unfreeze com `target` fora de `service`/`device` |
| `404` | `KCF128` freeze target not found | alvo inexistente **ou de outra conta** (opaco por desenho) |
| `404` | `KCF125` incident not found | incidente inexistente **ou de outra conta** (opaco por desenho) |

Owner-gate: `POST /v1/services/status` só aceita a conta dona (`KCF042`
interno vira o mesmo `404 KCF041` na borda, para não revelar recurso alheio;
contrato em 2 camadas: `errors-reg` trava o motivo interno, `errors-xacct`
trava o corpo opaco via HTTP).
`handleRegisterDevice` responde `429` apenas para limite; erro de validação é
`400`. Códigos internos que nunca cruzam a borda com identidade própria:
`KCF022`/`KCF060` (vira `404` opaco), `KCF061` (vira `400` sem serviceId/token
no corpo). Todo `KCFnnn` emitido sai de um construtor `err*()` em
`model/Errors.kf` — nenhum literal inline fora dele.
Família outcome→HTTP single-source (cada uma com função pura + trava que
quebra ao mudar um ramo ou vazar o detalhe): `publishHttpStatus`/
`publishError` (limite 429, validação 400, resto 404 opaco),
`domainHttpStatus`/`domainError` (formato 400, conflito 409, resto 404 opaco),
`verifyDomainError` (KCF122→404 opaco, resto→409) e `revokeTokenError`
(ambiguous→409 com KCF063, resto→404 opaco; casa por outcome, sem
`indexOf`). Auditoria: `grep 'indexOf("KCF'
src/kofcloud/control/ControlPlane.kf` só acusa 5 linhas — todas nos corpos
de `publishHttpStatus` (2), `domainHttpStatus` (2) e `verifyDomainError` (1).
`KCF123` é reservado (faixa KCF120–KCF141, domínio próprio/ambiguidade/contenção): nunca emitido,
sem `Hint:` por desenho — a trava `errors-hint-all` quebra se alguém emitir
sem dica e se o reservado ganhar dica.
