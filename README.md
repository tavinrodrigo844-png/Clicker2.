# Sinal Clicker

App Android (Kotlin) com 3 marcadores flutuantes (A azul / V vermelho / E amarelo).
Quando a sua API manda um sinal, o serviço de acessibilidade toca no marcador da cor.

## API esperada (mesmo contrato da extensão BAC BO PRO)
- `GET {url}/events`  -> SSE, `event: signal`, `data: {json}`
- `GET {url}/signal`  -> JSON do sinal atual (consulta a cada 2 s, reserva)

```json
{ "side": "A|V|E", "attempt": 0, "clicks": {"color": 1, "tie": 0},
  "created_at": "2026-12-10T12:00:00Z", "server_now": "2026-12-10T12:00:01Z" }
```

## Compilar
1. Abra a pasta no Android Studio (Koala ou mais novo) e aguarde o Gradle sync.
2. Run no celular (ou Build > Build APK) e instale.
3. Abra o app > Ativar serviço de acessibilidade.
   Android 13+: se estiver cinza, Info do app > menu ⋮ > "Permitir configurações restritas".

## Onde mexer na lógica
`SignalLogic.kt` -> `plan(signal, session)` devolve a lista de toques.

## Instalar pelo GitHub (sem Android Studio)
1. Suba esta pasta num repositório (branch main).
2. Aba Actions > "Build APK" roda sozinho a cada push (ou Run workflow).
3. Baixe `SinalClicker-apk` em Artifacts, ou crie a tag `v1.0` e baixe `SinalClicker.apk` em Releases.
