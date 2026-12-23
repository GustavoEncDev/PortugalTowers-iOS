# Portugal Towers iOS — passagem para a próxima sessão

Ponto de partida para uma sessão nova: **refazer a UI/UX do app completo** com as skills de design iOS.
Abre a sessão na pasta `PortugalTowers/` (a raiz do projeto, onde está `.claude/skills`).

## Skills a usar (por esta ordem)

| Skill | Onde | Para quê |
|---|---|---|
| `ios-ui-critique` | `.claude/skills/` | Auditar cada ecrã (rubrica de 5 dimensões + anti-padrões) a partir de screenshots do Simulador |
| `ios-ui-screen-patterns` | `.claude/skills/` | Receitas por tipo de ecrã: dashboard (Rede), detalhe (Antena), feed (Comunidade), definições |
| `ios-ui-design-system` | `.claude/skills/` | Tokens: tipografia, cores semânticas, espaçamento 8 pt, raios contínuos, molas, hápticos |
| `mobile-design` (`platform-ios.md`) | `.claude/skills/` | Checklist HIG: Dynamic Type, alvos ≥ 44 pt, VoiceOver, Reduce Motion |
| Plugin **SwiftUI App Design** | conta claude.ai (já ativo) | `/review` e `/screen` para SwiftUI; disponível em sessões novas |

Fluxo sugerido: screenshot de cada ecrã → `ios-ui-critique` → corrigir com `ios-ui-screen-patterns` + `ios-ui-design-system` → screenshot outra vez.

## Estado atual

- **Projeto:** `ios/PortugalTowers.xcodeproj`, SwiftUI, iOS 26 (Liquid Glass), Swift 6 com isolamento MainActor por omissão. Toda a UI em **português de Portugal**.
- **Compilar e correr** (Simulador iPhone 17 Pro, UDID `3BE3CA71-DFED-4C18-9BB6-FF06BB86FAB7`, localização Lisboa):
  ```bash
  cd ios && xcodebuild -project PortugalTowers.xcodeproj -scheme PortugalTowers -destination 'id=3BE3CA71-DFED-4C18-9BB6-FF06BB86FAB7' -derivedDataPath /tmp/pt-dd CODE_SIGNING_ALLOWED=NO build
  xcrun simctl install 3BE3CA71-DFED-4C18-9BB6-FF06BB86FAB7 /tmp/pt-dd/Build/Products/Debug-iphonesimulator/PortugalTowers.app
  xcrun simctl launch 3BE3CA71-DFED-4C18-9BB6-FF06BB86FAB7 com.bakertelekom.portugaltowers
  ```
- A máquina é lenta (Hackintosh sem GPU suportada): o Simulador demora; usar `xcrun simctl io <UDID> screenshot` se o painel ficar preto.

### Ecrãs

| Separador | Ficheiro | Estado |
|---|---|---|
| Rede | `Features/Network/NetworkView.swift` | Lista nativa insetGrouped: SIM, antena mais próxima (mapa), "Perto de ti", menu de contexto. Revisto. |
| Mapa | `Features/Map/SitesMapView.swift` | Satélite por omissão, marcadores estilo GeoRadio (disco + torre + anel do operador), pontos pequenos quando afastado, filtros em vidro. |
| Antena (ficha) | `Features/Site/SiteDetailView.swift` | Lista nativa: morada, distância, altura, fotos (envio), células por operador → eNB → setores S1/S2/S3 → CID/LCID/PCI/TAC/ARFCN. |
| Comunidade | `Features/Community/CommunityView.swift` | **Ainda no estilo antigo** (cartões próprios). Prioridade da revisão. |
| Velocidade | `Features/Speedtest/SpeedtestView.swift` | Só marcador de posição; motor do teste por portar. |
| Definições | `Features/Settings/SettingsView.swift` | Form nativo; rever. |

### Dados
- API `https://portugaltowers.eu` (`API/APIClient.swift`, modelos em `API/Models.swift`).
- Base offline `/database/268.pto` (moradas, células, bandas) em `Data/SiteDirectory.swift`; geocodificação inversa como recurso.
- Setores: último dígito do local cell id → 0/1/4/7 = S1, 2/5/8 = S2, 3/6/9 = S3 (igual a `SectorLabel.kt` no Android).
- Segredo HMAC só em `Config/Secrets.xcconfig` (ignorado pelo git), nunca no código.

## O que falta (além da revisão de UI)
1. Comunidade e Definições ao nível de Rede/Antena.
2. Ecrã Velocidade: portar `speedtest/SpeedTestClient` do Android, `POST /api/speedtests` assinado.
3. Estados vazios/erro com "Tentar novamente" em todos os ecrãs.
4. Ícone do app (AppIcon vazio).
5. iPhone dobrável (Duo): layout de dois painéis no ecrã aberto (Simulador tem `set_posture`; ver lógica foldable no Android).
6. Testar modo escuro e tamanhos de letra grandes.
