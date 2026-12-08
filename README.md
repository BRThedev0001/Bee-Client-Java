# Bee Client - Java Edition

Mod Fabric para Minecraft 1.21.1 (Java 21). Software proprietário, código fechado - veja `LICENSE`,
`CREDITS.md` e `docs/AI_PROJECT_POLICY.md`. Versão atual: **0.1.3-rc.1** (release candidate: depende dos testes em jogo de Nametags, Tracers e AutoTotem; veja
`docs/AUDITORIA-0.1.3.md`).
A 0.1.1 foi validada em jogo pelo responsável do projeto (`docs/AUDITORIA-0.1.1.md`); a 0.1.2 está em
`docs/AUDITORIA-0.1.2.md`.

## Módulos
**Funcionais:** Sprint, FullBright, Zoom, AutoTool, AutoEat (0.1.1, validados), AutoArmor, ESP, AutoLog (0.1.2, testados
em jogo pelo responsável) e **Nametags, Tracers, AutoTotem (0.1.3, aguardando teste em jogo)**, mais Notifications,
ClickGUI e HUD. **Apenas interface (tag WIP, não podem ser ligados):** os outros 15 módulos planejados.

## Compilar
1. JDK 21 (Temurin recomendado). 2. `./gradlew build` -> `build/libs/bee-client-java-0.1.2-rc.1.jar`.
3. `./gradlew runClient` para testar no cliente de desenvolvimento. 4. Versões em `gradle/libs.versions.toml`
(Gradle 8.10, Loom 1.7.4, Yarn): não atualizar sem necessidade.

## Uso
- **Right Shift**: abre/fecha a ClickGUI. Esquerdo liga/desliga | direito: configurações | meio: tecla |
  arraste o cabeçalho para mover | digite para buscar | **HUD Editor** no canto superior direito (ou `.hud`).
- Comandos (prefixo `.`): `help`, `toggle`, `bind`, `config save|load|list|reset`, `prefix`, `gui`, `hud`,
  `about`. Comandos não vão para o chat do servidor; para enviar texto que começa com `.`, repita o prefixo.
- Configuração: `.minecraft/config/beeclient/` (`client.json` e `profiles/<nome>.json`).

## Estrutura
`core` · `event` · `module` (client, misc, movement, player, render, preview) · `logic` (regras puras, testáveis)
· `setting` · `config` · `command` · `gui` · `hud` · `render` · `notification` · `mixin` · `util`.
Há **um** mixin (`GameRendererMixin`, só para o Zoom; justificativa no código). Módulos usam
`listen(Events.PreTick.class, ...)`; os listeners só ficam ativos enquanto o módulo está ligado e um erro neles
desliga o módulo automaticamente.

## Documentação
`docs/AUDITORIA-0.1.1.md` (auditoria, testes, pendências) · `docs/DISTRIBUICAO.md` · `docs/AI_PROJECT_POLICY.md`
· `CHANGELOG.md` · `CREDITS.md`.
