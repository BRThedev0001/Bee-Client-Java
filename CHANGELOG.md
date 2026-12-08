# Changelog

## 0.1.3-rc.1 (em validação - depende dos testes em jogo)
### Adicionado
- **Nametags** (Render): etiqueta em mundo, visível através de blocos, com nome, vida (verde/amarelo/vermelho),
  armadura (pontos) e distância. `Players` e `Mobs` independentes, `Distance`, `Health`, `Armor`, `Range`, `Scale`,
  `Background`. O texto cresce com a distância para continuar legível. Enquanto ligado, suprime a etiqueta padrão do
  jogo nas entidades que desenha (mixin separado e não obrigatório: `beeclient.nametags.mixins.json`).
- **Tracers** (Render): linhas do centro da tela ao centro das entidades, visíveis através de blocos. `Players`,
  `Mobs`, `Range`, `Width`, `Player color`, `Mob color` (Theme, White, Red, Green, Blue, Yellow, Purple).
- **AutoTotem** (Combat): mantém um Totem da Imortalidade na mão secundária com `SWAP` (botão 40), o mesmo comando
  do jogo (sem perder nem duplicar itens), confirma a troca por 5 ticks e pausa após 3 falhas seguidas. `Delay`,
  `Health` (abaixo dele a troca é imediata) e `Offhand` (Empty only, Always, Keep shield).
- Classes compartilhadas: `EntityKinds`, `LineRenderer`; lógica pura em `NametagMath`, `TracerMath`, `AutoTotemLogic`.
- Testes: 79 (21 novos).
### Alterado
- `Events.Render3D` ganhou o campo `camera` (necessário para o billboard do Nametags e a direção do Tracers).
  ESP, AutoArmor e AutoLog não foram alterados.

## 0.1.2-rc.1 (em validação - a 0.1.2 final depende dos testes em jogo)
### Adicionado
- **AutoArmor** (Player): equipa a melhor armadura do inventário (proteção, resistência, encantamentos e
  durabilidade), uma ação por vez, com `Delay`. Não troca elytra, não age com inventário aberto/Criativo e faz
  pausa longa se a troca não surtir efeito (ex.: inventário cheio).
- **ESP** (Render): caixas em linha, visíveis através de blocos, para jogadores, mobs e itens (`Players`, `Mobs`,
  `Items`, `Range`, `Width`). Só desenha; não altera entidades. Custo zero com o módulo desligado.
- **AutoLog** (Combat): desconecta do servidor quando a vida chega ao limite (`Health`); `Disable after log`
  evita sair de novo ao reconectar. Não age em mundo local.
- Evento `Render3D` (via `WorldRenderEvents.LAST`). Testes: 58 (11 novos).
### Alterado
- ESP: removida a opção `Mode` (existia só no preview e não fazia nada). Perfis antigos continuam carregando.

## 0.1.1
Validada em jogo pelo responsável do projeto (relato: "tudo certo"; sem registro detalhado por módulo).
Alterações abaixo, preparadas como 0.1.1-rc.1.
### Adicionado
- Módulos funcionais: **Sprint**, **FullBright** (Gamma / Night Vision), **Zoom** (ampliação óptica suave),
  **AutoTool** e **AutoEat**. Cada um com lógica separada e testada (`dev.beeclient.logic`).
- Evento `PreTick` (início do tick) para os módulos agirem antes da entrada do jogo.
- Falha segura: erro em listener ou em `onEnable` desativa o módulo e avisa; o estado nunca fica "ligado" após falha.
- Ao fechar o jogo, os módulos restauram opções/teclas/efeitos que alteraram (sem mudar o estado salvo).
- Comando `.about` (versão, desenvolvedor, integridade). Verificação informativa da assinatura do JAR.
- Testes automatizados: 47 (módulos, persistência JSON, lógica dos 5 módulos, integridade).
- Documentos: `LICENSE` (rascunho proprietário), `CREDITS.md`, `docs/AI_PROJECT_POLICY.md`, `docs/DISTRIBUICAO.md`,
  `docs/AUDITORIA-0.1.1.md`. CI com assinatura opcional e `SHA256SUMS`.
### Alterado
- Módulos ainda não implementados **não podem mais ser ligados** (antes apareciam ativos sem fazer nada) e
  não aparecem na ArrayList do HUD. Mensagens e descrições revisadas em português.
- `ModeSetting` rejeita padrão fora da lista de modos (causa raiz da falha de teste da 0.1.0).
- `ConfigManager` não depende mais do `BeeClient` (testável). Loom fixado em 1.7.4. Sem sources jar.
### Corrigido
- Contagem de previews na 0.1.0: eram 24 (o changelog dizia 25).
- Removida a opção "Omni" do Sprint (não fazia nada).

## 0.1.0 (base e interface)
- Base Fabric 1.21.1, eventos, módulos, settings, perfis JSON, comandos, ClickGUI, HUD + editor, notificações,
  temas. Gameplay ainda não implementado (previews).
