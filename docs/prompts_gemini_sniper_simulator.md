# Prompts para Gemini Flash Lite 3.1 — Sniper Simulator

**Objetivo deste documento:** reunir prompts prontos, detalhados e contextualizados para as tarefas "simples" do projeto (UI, Input, gerenciamento de cena, áudio, animações, dados de missão, menus). Estes prompts foram escritos para compensar o contexto limitado do Gemini Lite, incluindo em cada um: contexto do projeto, requisitos técnicos, convenções de nomenclatura e formato de saída esperado.

**Como usar:**
1. Copie o prompt completo (incluindo o bloco de "Contexto do Projeto" no início da sessão).
2. Cole no Gemini, um prompt por vez.
3. Salve o script gerado na pasta indicada em `Scripts/`.
4. Teste no Unity antes de avançar para o próximo prompt.
5. Se o Gemini "esquecer" de algo, cole novamente o bloco de contexto fixo (seção 0).

---

## 0. Bloco de Contexto Fixo (cole antes de QUALQUER prompt novo)

Guarde este bloco em um arquivo separado (`contexto_fixo.txt`) e cole no início de cada nova conversa com o Gemini, especialmente se abrir uma sessão nova:

```
CONTEXTO DO PROJETO — NÃO GERAR CÓDIGO AINDA, APENAS MEMORIZAR:

Nome do projeto: Sniper Simulator
Motor: Unity (URP - Universal Render Pipeline), C#
Plataforma de desenvolvimento: Ubuntu, builds para Linux e Windows (Steam)
Gênero: Simulador tático de precisão para treinamento policial urbano

Convenções de código:
- Namespace raiz: SniperSim
- PascalCase para classes e métodos públicos
- camelCase para variáveis privadas, prefixo _ para campos privados (_exemplo)
- Todos os scripts devem ter comentários em português explicando cada método público
- Usar [SerializeField] private ao invés de public para expor campos no Inspector
- Nunca usar Find() ou GetComponent em Update() (cache no Awake/Start)
- Sempre adicionar namespace using UnityEngine; no topo

Estrutura de pastas dos scripts:
Assets/Scripts/
  ├── UI/
  ├── Input/
  ├── SceneManagement/
  ├── Audio/
  ├── Animation/
  ├── Mission/
  ├── Data/ (ScriptableObjects)
  └── Utils/

Scripts já existentes no projeto (gerados separadamente, não recriar):
- ProjectileTrajectory.cs (física de trajetória balística)
- ContinuousRaycastProjectile.cs (detecção de colisão em alta velocidade)
- RifleSway.cs (movimento involuntário da mira com Perlin Noise)
- WindSystem.cs (vento 3D e deflexão)
- AggressorAI.cs (movimentação e detecção do agressor)

Confirme que entendeu o contexto antes de eu enviar a próxima solicitação.
```

---

## SPRINT 1 — Core Physics & Camera (Semanas 1-2)

### 1.1 Sistema de Câmera de Sniper (Zoom + Look)

```
Crie um script C# para Unity chamado CameraZoomController.cs, dentro do
namespace SniperSim.Input, para um simulador de tiro de precisão tático.

CONTEXTO:
Este script controla a câmera em primeira pessoa de um atirador em uma
posição fixa (não há movimento de corpo, apenas rotação de mira e zoom
de luneta).

REQUISITOS FUNCIONAIS:
1. Rotação de câmera (look) usando o mouse:
   - Sensibilidade horizontal e vertical configuráveis separadamente
     via [SerializeField] (padrão: 2.0f cada)
   - Limitar rotação vertical entre -80 e 80 graus (evitar flip)
   - Suavização opcional (lerp) com fator configurável (padrão: 0 = sem
     suavização, direto)

2. Sistema de zoom com múltiplos níveis fixos (não contínuo):
   - Array de valores de FOV (Field of View): [60, 25, 10, 5, 2] graus
     representando: sem luneta, 4x, 10x, 20x, 40x
   - Scroll do mouse para cima = próximo nível de zoom (reduz FOV)
   - Scroll do mouse para baixo = nível anterior (aumenta FOV)
   - Transição de FOV deve ser suave usando Mathf.Lerp ao longo de
     0.15 segundos (não instantânea)
   - Evento público (UnityEvent<int>) chamado OnZoomLevelChanged que
     dispara sempre que o nível muda, passando o índice do novo nível

3. Referência à câmera:
   - Usar [SerializeField] private Camera _targetCamera
   - Se não for atribuída no Inspector, buscar com GetComponent no Awake
     e logar um Warning se não encontrar

4. Método público:
   - public int CurrentZoomLevel { get; private set; }
   - public float CurrentFOV => retorna o FOV atual da câmera
   - public void SetZoomLevel(int index) — permite forçar um nível
     específico externamente (será usado pelo sistema de missões)

RESTRIÇÕES:
- Não usar Update() para nada além de input e lerp (nada de lógica de
  jogo aqui)
- Cursor.lockState deve ser travado como CursorLockMode.Locked no
  Start(), e liberado se a tecla Escape for pressionada
- Comentar cada bloco de lógica em português

FORMATO DE SAÍDA:
Retorne apenas o código C# completo do arquivo, pronto para salvar como
CameraZoomController.cs, sem explicações antes ou depois.
```

---

### 1.2 Controles de Entrada (Input Manager)

```
Crie um script C# para Unity chamado PlayerInputHandler.cs, dentro do
namespace SniperSim.Input, para o Sniper Simulator (projeto de contexto
já compartilhado).

CONTEXTO:
O jogador fica em uma posição fixa (deitado/apoiado), não anda pelo
cenário nesta fase do protótipo. As únicas ações são: mirar (mouse, já
tratado por outro script), segurar respiração, disparar e resetar a
simulação.

REQUISITOS FUNCIONAIS:
1. Usar o novo Input System da Unity (com Input Actions) OU o sistema
   legado (Input.GetKey) — gere a versão com o sistema LEGADO
   (Input.GetKeyDown / GetKeyUp / GetMouseButtonDown) para simplicidade,
   pois o projeto ainda não tem um Input Actions asset configurado.

2. Ações mapeadas:
   - Botão esquerdo do mouse (GetMouseButtonDown(0)): disparar
     → deve invocar um UnityEvent público chamado OnFirePressed
     → deve respeitar um cooldown configurável (_fireCooldown, padrão
       2.5 segundos, simulando o manejo do ferrolho) durante o qual
       novos cliques são ignorados
   - Tecla Espaço mantida pressionada (GetKey): segurar respiração
     → enquanto pressionada, invoca OnHoldBreathStart uma única vez
       (ao apertar) e OnHoldBreathEnd uma única vez (ao soltar)
     → não deve disparar o evento repetidamente a cada frame
   - Tecla R (GetKeyDown): resetar simulação
     → invoca UnityEvent público OnResetRequested
   - Tecla Escape (GetKeyDown): pausar/despausar
     → invoca UnityEvent público OnPauseToggled
     → também deve alternar Time.timeScale entre 1 e 0 diretamente

3. Expor propriedades públicas somente leitura:
   - public bool IsHoldingBreath { get; private set; }
   - public bool CanFire { get; private set; } (false durante cooldown)
   - public float FireCooldownRemaining { get; private set; } (para UI
     mostrar uma barra de recarga do ferrolho)

RESTRIÇÕES:
- Todo o código de detecção de tecla deve ficar isolado dentro de
  métodos privados nomeados HandleFireInput(), HandleBreathInput(),
  HandleResetInput(), HandlePauseInput(), chamados a partir de Update()
- Comentários em português explicando o propósito de cada UnityEvent
- Usar [Header("Configurações")] e [Header("Eventos")] para organizar
  o Inspector

FORMATO DE SAÍDA:
Apenas o código C# completo do arquivo PlayerInputHandler.cs.
```

---

### 1.3 HUD Básico (Retículo, Distância, FOV)

```
Crie um script C# para Unity chamado SniperHUDController.cs, dentro do
namespace SniperSim.UI, para o Sniper Simulator.

CONTEXTO:
A UI usa Unity UGUI (Canvas tradicional, não UI Toolkit). Já existe um
Canvas na cena chamado "HUD_Canvas" com os seguintes elementos filhos
que devem ser referenciados via [SerializeField]:
- Image "Crosshair_Center" (retículo simples desenhado como imagem)
- Text (TextMeshProUGUI) "Text_Distance" — mostra distância até o alvo
- Text (TextMeshProUGUI) "Text_ZoomLevel" — mostra o zoom atual (ex: "10x")
- Text (TextMeshProUGUI) "Text_WindIndicator" — mostra vento (placeholder
  por enquanto, será conectado ao WindSystem depois)
- Image "Image_BreathMeter" — barra de tipo "Fill Amount" (0 a 1)
  representando o fôlego restante do jogador

REQUISITOS FUNCIONAIS:
1. Atualizar Text_Distance a cada 0.2 segundos (não a cada frame, para
   performance) com a distância em metros até o objeto com a tag
   "Target" mais próximo da câmera principal, usando Raycast a partir
   do centro da tela (Camera.main.ViewportPointToRay(0.5, 0.5, 0)).
   Formato: "150m" (arredondado, sem casas decimais).

2. Método público UpdateZoomDisplay(int zoomLevel, float fov) — deve
   ser chamado externamente pelo CameraZoomController via seu evento
   OnZoomLevelChanged. Deve mostrar o texto como "4x", "10x", "20x" etc,
   calculado a partir de uma tabela fixa de multiplicadores correspondente
   aos índices [0,1,2,3,4] = ["Sem zoom","4x","10x","20x","40x"].

3. Método público UpdateBreathMeter(float normalizedValue01) — atualiza
   o fillAmount da Image_BreathMeter, fazendo clamp entre 0 e 1.

4. Método público SetWindIndicatorText(string texto) — apenas atribui
   o texto recebido ao Text_WindIndicator (a lógica de vento virá de
   outro script depois).

5. O retículo (Crosshair_Center) deve ficar OCULTO (SetActive(false))
   sempre que o zoom estiver ativo (zoomLevel > 0), pois nesses casos
   a mira da luneta (outro elemento visual, fora do escopo deste script)
   assume o lugar.

RESTRIÇÕES:
- Usar TextMeshProUGUI, não Text legado
- Cachear a referência de Camera.main no Awake (não chamar Camera.main
  repetidamente)
- Usar InvokeRepeating ou uma coroutine simples para o intervalo de
  0.2s da distância, não Update() puro
- Comentários em português

FORMATO DE SAÍDA:
Apenas o código C# completo do arquivo SniperHUDController.cs.
```

---

### 1.4 Gerenciador de Cena Inicial (Bootstrap)

```
Crie um script C# para Unity chamado GameBootstrap.cs, dentro do
namespace SniperSim.SceneManagement, para o Sniper Simulator.

CONTEXTO:
Este script roda uma única vez quando a cena de gameplay carrega. Ele
não contém lógica de jogo, apenas inicialização e conexão de eventos
entre os sistemas (um "orquestrador" leve).

REQUISITOS FUNCIONAIS:
1. No Awake(): 
   - Configurar Application.targetFrameRate = 60
   - Configurar Time.timeScale = 1
   - Logar no console: "[GameBootstrap] Cena inicializada: " + nome da
     cena atual (usar SceneManager.GetActiveScene().name)

2. Referências via [SerializeField] (apenas declarar, sem implementar
   a lógica interna desses outros scripts, pois eles não existem ainda
   ou serão gerados separadamente):
   - PlayerInputHandler _inputHandler
   - SniperHUDController _hudController

3. No Start(), conectar eventos (inscrever métodos):
   - _inputHandler.OnResetRequested.AddListener(ReloadCurrentScene)
   - _inputHandler.OnPauseToggled.AddListener(TogglePauseUI)

4. Implementar os métodos privados:
   - void ReloadCurrentScene() — recarrega a cena atual usando
     SceneManager.LoadScene(SceneManager.GetActiveScene().buildIndex)
   - void TogglePauseUI() — por enquanto, apenas loga
     "[GameBootstrap] Pausa alternada" (será expandido depois com um
     menu de pausa)

5. Adicionar um método público estático:
   - public static void LoadScene(string sceneName) — wrapper simples
     em torno de SceneManager.LoadScene para ser chamado de botões de UI
     no futuro (menus)

RESTRIÇÕES:
- Adicionar using UnityEngine.SceneManagement;
- Comentários em português
- Não implementar lógica de negócio aqui, apenas orquestração e
  chamadas para os outros sistemas

FORMATO DE SAÍDA:
Apenas o código C# completo do arquivo GameBootstrap.cs.
```

---

## SPRINT 2 — Vento & Alvos Dinâmicos (Semanas 3-4)

### 2.1 UI do Anemômetro / Indicador de Vento

```
Crie um script C# para Unity chamado WindIndicatorUI.cs, dentro do
namespace SniperSim.UI, para o Sniper Simulator.

CONTEXTO:
Este script é PURAMENTE visual — ele recebe dados de vento já calculados
por outro script (WindSystem.cs, que não deve ser recriado) e apenas
exibe essa informação na tela. Não calcule física de vento aqui.

REQUISITOS FUNCIONAIS:
1. Referências via [SerializeField]:
   - RectTransform _arrowIndicator (uma seta de UI que gira para
     indicar direção do vento)
   - TextMeshProUGUI _speedText (mostra velocidade em m/s, ex: "8 m/s")
   - Image _intensityBar (barra de fillAmount 0 a 1 representando
     intensidade relativa a um máximo configurável)

2. Método público:
   public void UpdateWindDisplay(Vector3 windDirection, float windSpeed,
   float maxExpectedSpeed)
   - Deve rotacionar _arrowIndicator no eixo Z para apontar na direção
     do vento, projetada no plano da tela (usar apenas os componentes
     X e Z do vetor de vento, convertendo para ângulo com
     Mathf.Atan2(direction.x, direction.z) * Mathf.Rad2Deg)
   - Deve atualizar _speedText com o valor formatado: velocidade
     arredondada para 1 casa decimal + " m/s"
   - Deve atualizar _intensityBar.fillAmount com
     Mathf.Clamp01(windSpeed / maxExpectedSpeed)
   - Se windSpeed for menor que 0.5, esconder a seta (SetActive false)
     e mostrar o texto "Sem vento" no lugar da velocidade

3. Adicionar um pequeno efeito visual: quando o vento mudar de
   categoria (fraco: <5 m/s, moderado: 5-12 m/s, forte: >12 m/s), mudar
   a cor de _intensityBar.color para verde, amarelo ou vermelho
   respectivamente (usar Color.Lerp não é necessário, pode ser direto)

RESTRIÇÕES:
- Não implementar cálculo de deflexão de projétil aqui, isso é de outro
  script
- Comentários em português
- Usar TextMeshProUGUI

FORMATO DE SAÍDA:
Apenas o código C# completo do arquivo WindIndicatorUI.cs.
```

---

### 2.2 Estrutura de Dados de Missão (ScriptableObject)

```
Crie um script C# para Unity chamado MissionData.cs, dentro do
namespace SniperSim.Data, para o Sniper Simulator.

CONTEXTO:
Este é um ScriptableObject que representa os dados configuráveis de
UMA missão/fase do jogo. Ele será criado como assets (.asset) no
Editor da Unity para cada fase (ex: "Fase1_StandDeTiro",
"Fase2_RefemUrbano"), permitindo que o design de fases seja feito sem
mexer em código.

REQUISITOS FUNCIONAIS:
Criar a classe com [CreateAssetMenu(fileName = "NovaMissao", menuName =
"SniperSim/Mission Data")] contendo os seguintes campos públicos
serializados, todos com [Header] organizando em grupos e [Tooltip]
explicando cada um em português:

Grupo "Identificação":
- string missionName
- string missionDescription (multiline via [TextArea(3,6)])
- int missionIndex (ordem de exibição no menu)

Grupo "Alvo":
- float targetDistanceMeters
- bool targetIsMoving
- enum MovementPattern { Static, Linear, ZigZag } targetMovementPattern
- float targetMovementSpeed (usado apenas se targetIsMoving = true)

Grupo "Ambiente":
- float windSpeedMin
- float windSpeedMax
- bool windDirectionRandom
- Vector3 fixedWindDirection (usado se windDirectionRandom = false)

Grupo "Regras":
- float timeLimitSeconds (0 = sem limite)
- int maxCiviliansInScene
- bool civilianPresent
- bool trainingModeAllowed (permite indicador visual de impacto)

Grupo "Recompensa/Avaliação":
- int scoreBaseValue
- float accuracyBonusMultiplier

REQUISITOS ADICIONAIS:
- Adicionar um método público:
  public string GetDifficultySummary() — retorna uma string amigável
  concatenando distância, vento e se há civis, por exemplo:
  "300m | Vento: 5-12 m/s | Civis presentes"
- Adicionar validação simples com OnValidate() do Unity: se
  windSpeedMin for maior que windSpeedMax, corrigir automaticamente
  trocando os valores e logar um Warning

RESTRIÇÕES:
- using UnityEngine; apenas, nenhuma outra dependência
- Comentários em português em cada campo relevante
- O enum MovementPattern deve ficar dentro do mesmo arquivo, fora da
  classe principal ou como enum aninhado (a sua escolha, mas seja
  consistente)

FORMATO DE SAÍDA:
Apenas o código C# completo do arquivo MissionData.cs.
```

---

### 2.3 Sistema de Áudio (Disparo, Ambiente)

```
Crie um script C# para Unity chamado AudioManager.cs, dentro do
namespace SniperSim.Audio, para o Sniper Simulator. Este deve ser um
Singleton simples (persistente entre cenas).

CONTEXTO:
Precisamos de um gerenciador central de áudio que outros scripts
(disparo, UI, eventos de missão) possam chamar sem precisar ter
referências diretas a AudioSources espalhados pela cena.

REQUISITOS FUNCIONAIS:
1. Implementar como Singleton:
   - public static AudioManager Instance { get; private set; }
   - No Awake(): se já existir uma instância, destruir este gameObject
     (DestroyImmediate ou Destroy); caso contrário, atribuir Instance =
     this e chamar DontDestroyOnLoad(gameObject)

2. Estrutura de dados interna:
   - Um array serializado de uma classe/struct chamada SoundEntry
     contendo: string id (identificador único, ex: "rifle_shot"),
     AudioClip clip, [Range(0,1)] float volume (padrão 1)
   - Armazenar internamente em um Dictionary<string, SoundEntry> montado
     no Awake a partir do array, para busca rápida por id

3. Dois AudioSource internos (criados via [SerializeField] ou
   AddComponent no Awake):
   - _sfxSource (para efeitos únicos como disparo)
   - _ambientSource (para loop de ambiente urbano, com .loop = true)

4. Métodos públicos:
   - public void PlaySFX(string soundId) — busca no dicionário e toca
     via _sfxSource.PlayOneShot(clip, volume). Se o id não existir,
     logar Warning "[AudioManager] Som não encontrado: " + soundId
   - public void PlayAmbient(string soundId) — para o ambiente atual
     (se houver) e toca o novo via _ambientSource.clip + Play(), com
     loop
   - public void StopAmbient()
   - public void SetMasterVolume(float value01) — ajusta
     AudioListener.volume com Mathf.Clamp01

RESTRIÇÕES:
- Usar [System.Serializable] na struct/classe SoundEntry para aparecer
  no Inspector
- Comentários em português
- Não usar Resources.Load — todos os clipes vêm do array configurado
  no Inspector

FORMATO DE SAÍDA:
Apenas o código C# completo do arquivo AudioManager.cs.
```

---

### 2.4 Animação Simples de Recuo do Rifle

```
Crie um script C# para Unity chamado RifleRecoilAnimation.cs, dentro do
namespace SniperSim.Animation, para o Sniper Simulator.

CONTEXTO:
Este script não usa o sistema de Animator/Animation Clips da Unity —
ele faz uma animação procedural simples de recuo movendo um
Transform (o modelo da arma) para trás e depois retornando, via
código, sem depender de um outro script que ainda não existe
(o disparo real).

REQUISITOS FUNCIONAIS:
1. Referências:
   - [SerializeField] private Transform _rifleModelTransform (o objeto
     visual da arma a ser animado)
   - Guardar a posição local original no Awake (_originalLocalPosition)

2. Parâmetros configuráveis via [SerializeField]:
   - float _recoilDistance (padrão 0.08, em metros, deslocamento no
     eixo Z local, para trás)
   - float _recoilDuration (padrão 0.08 segundos, tempo de ida)
   - float _returnDuration (padrão 0.35 segundos, tempo de volta, mais
     lento que a ida)
   - AnimationCurve _recoilCurve (curva de ida, padrão linear se não
     configurada)
   - AnimationCurve _returnCurve (curva de volta, padrão ease-out se
     não configurada)

3. Método público:
   public void TriggerRecoil()
   - Deve iniciar uma Coroutine chamada PlayRecoilSequence()
   - Se uma animação de recuo já estiver rodando, deve pará-la (
     StopCoroutine) antes de iniciar uma nova, para evitar
     sobreposição/bugs visuais em disparos rápidos

4. A coroutine deve:
   - Mover _rifleModelTransform.localPosition de _originalLocalPosition
     até _originalLocalPosition + Vector3.back * _recoilDistance ao
     longo de _recoilDuration, usando a curva _recoilCurve
   - Em seguida, mover de volta até _originalLocalPosition ao longo de
     _returnDuration, usando _returnCurve
   - Usar Time.deltaTime acumulado (não WaitForSeconds fixo) para
     suavidade

RESTRIÇÕES:
- Não depender de Animator Controller
- Comentários em português
- Garantir que, se o objeto for desativado no meio da animação, a
  coroutine pare corretamente (usar OnDisable() para
  StopAllCoroutines())

FORMATO DE SAÍDA:
Apenas o código C# completo do arquivo RifleRecoilAnimation.cs.
```

---

## SPRINT 3 — Missões & Dificuldade (Semanas 5-6)

### 3.1 Menu de Seleção de Fase

```
Crie um script C# para Unity chamado MissionSelectMenu.cs, dentro do
namespace SniperSim.UI, para o Sniper Simulator.

CONTEXTO:
Esta é a tela de menu onde o jogador escolhe qual fase/missão jogar.
As fases são representadas por assets do tipo MissionData (já existente
no projeto, um ScriptableObject com campos como missionName,
missionDescription, missionIndex — não recriar essa classe).

REQUISITOS FUNCIONAIS:
1. Referências via [SerializeField]:
   - MissionData[] _availableMissions (array atribuído no Inspector
     com os assets de cada fase)
   - Transform _buttonsContainer (um objeto vazio com um Layout Group,
     onde os botões de missão serão instanciados)
   - GameObject _missionButtonPrefab (prefab de botão que contém um
     componente Button e um filho TextMeshProUGUI para o nome)
   - TextMeshProUGUI _selectedMissionDescriptionText (mostra a
     descrição da missão destacada/selecionada)

2. No Start():
   - Para cada item em _availableMissions, instanciar
     _missionButtonPrefab dentro de _buttonsContainer
   - Definir o texto do botão como mission.missionName
   - Adicionar um listener ao Button.onClick que chama
     OnMissionButtonClicked(mission) passando a referência correta
     (cuidado com o problema clássico de closure em loops — usar
     variável local dentro do loop)

3. Métodos:
   - private void OnMissionButtonClicked(MissionData mission) —
     atualiza _selectedMissionDescriptionText.text com
     mission.missionDescription e armazena a missão selecionada em uma
     variável privada _currentSelection
   - public void OnPlayButtonPressed() — deve:
     a) verificar se _currentSelection não é nulo (senão, logar Warning
        e não fazer nada)
     b) salvar a missão selecionada em um local acessível entre cenas,
        usando uma classe estática simples:
        SniperSim.Data.MissionSessionData.SelectedMission = _currentSelection;
        (crie essa classe estática auxiliar no mesmo arquivo ou
        assumir que já existe — se optar por criá-la, deixe claro no
        código com um comentário)
     c) carregar a cena de gameplay via
        UnityEngine.SceneManagement.SceneManager.LoadScene("Gameplay")

RESTRIÇÕES:
- Ordenar _availableMissions por missionIndex antes de instanciar os
  botões (usar LINQ OrderBy ou Array.Sort com comparador)
- Comentários em português
- Limpar filhos existentes de _buttonsContainer no Start() antes de
  instanciar (para permitir reload do menu sem duplicar botões)

FORMATO DE SAÍDA:
Apenas o código C# completo do arquivo MissionSelectMenu.cs.
```

---

### 3.2 Tela de Resultado (Vitória/Derrota)

```
Crie um script C# para Unity chamado ResultScreenController.cs, dentro
do namespace SniperSim.UI, para o Sniper Simulator.

CONTEXTO:
Esta tela aparece ao final de uma missão, seja por vitória ou derrota.
Ela é ativada por outro sistema (Mission Manager, que não deve ser
recriado aqui) que chama um método público passando os dados do
resultado.

REQUISITOS FUNCIONAIS:
1. Criar uma struct ou classe simples [System.Serializable]
   MissionResultData contendo:
   - bool wasSuccessful
   - string failureReason (vazio se sucesso; ex: "Civil atingido",
     "Tempo esgotado", "Agressor fugiu")
   - float accuracyPercentage
   - float timeTakenSeconds
   - int finalScore

2. Referências via [SerializeField]:
   - GameObject _resultPanelRoot (painel raiz, começa desativado)
   - TextMeshProUGUI _titleText (mostra "MISSÃO CUMPRIDA" ou "MISSÃO
     FALHOU")
   - TextMeshProUGUI _detailsText (mostra motivo da falha, ou
     estatísticas se sucesso)
   - TextMeshProUGUI _accuracyText
   - TextMeshProUGUI _timeText
   - TextMeshProUGUI _scoreText
   - Image _titleBackground (muda de cor: verde para sucesso, vermelho
     para falha)
   - Button _retryButton
   - Button _menuButton

3. Método público:
   public void ShowResult(MissionResultData result)
   - Ativa _resultPanelRoot (SetActive(true))
   - Pausa o jogo (Time.timeScale = 0)
   - Preenche todos os campos de texto formatados adequadamente:
     - _titleText: "MISSÃO CUMPRIDA" (verde) ou "MISSÃO FALHOU" (vermelho)
     - _detailsText: se falhou, mostra result.failureReason; se não,
       mostra "Alvo neutralizado com sucesso"
     - _accuracyText: "Precisão: " + valor formatado com 1 casa decimal
       + "%"
     - _timeText: "Tempo: " + conversão de segundos para formato "MM:SS"
     - _scoreText: "Pontuação: " + result.finalScore

4. No Awake() ou Start(), adicionar listeners:
   - _retryButton.onClick: retomar Time.timeScale = 1 e recarregar a
     cena atual (SceneManager.LoadScene com o buildIndex da cena ativa)
   - _menuButton.onClick: retomar Time.timeScale = 1 e carregar a cena
     "MainMenu" (ou "MissionSelect", ajuste o nome com um comentário
     indicando que pode precisar ser alterado)

RESTRIÇÕES:
- _resultPanelRoot deve estar desativado por padrão no Awake()
- Escrever um método privado auxiliar FormatTime(float seconds) que
  retorna string no formato "01:35"
- Comentários em português

FORMATO DE SAÍDA:
Apenas o código C# completo do arquivo ResultScreenController.cs.
```

---

### 3.3 Menu de Configurações (Áudio, Sensibilidade)

```
Crie um script C# para Unity chamado SettingsMenuController.cs, dentro
do namespace SniperSim.UI, para o Sniper Simulator.

CONTEXTO:
Menu de configurações básico, acessível a partir do menu principal e/ou
do menu de pausa. As configurações devem persistir entre sessões usando
PlayerPrefs.

REQUISITOS FUNCIONAIS:
1. Referências via [SerializeField]:
   - Slider _masterVolumeSlider (0 a 1)
   - Slider _mouseSensitivitySlider (0.1 a 5)
   - Toggle _invertYAxisToggle
   - TMP_Dropdown _graphicsQualityDropdown (opções: Baixa, Média, Alta)
   - Button _applyButton
   - Button _backButton

2. Chaves de PlayerPrefs (definir como constantes privadas no topo da
   classe):
   - "settings_master_volume" (float)
   - "settings_mouse_sensitivity" (float)
   - "settings_invert_y" (int, 0 ou 1)
   - "settings_graphics_quality" (int, índice)

3. No Start():
   - Carregar valores salvos do PlayerPrefs (com valores padrão
     sensatos caso não existam: volume 0.8, sensibilidade 2.0, invert
     false, qualidade índice 1 = Média)
   - Atualizar os componentes de UI (sliders, toggle, dropdown) com
     esses valores carregados SEM disparar os eventos onValueChanged
     ainda (evitar salvar novamente antes do usuário interagir)

4. Método público OnApplyButtonPressed():
   - Salvar todos os valores atuais dos componentes de UI no
     PlayerPrefs
   - Chamar PlayerPrefs.Save()
   - Aplicar imediatamente:
     - AudioListener.volume = valor do slider de volume
     - QualitySettings.SetQualityLevel(índice do dropdown)
   - Logar "[SettingsMenuController] Configurações salvas" no console

5. Método público OnBackButtonPressed():
   - Desativar o painel de configurações (SetActive false no próprio
     gameObject ou em um _rootPanel serializado — inclua o campo)

RESTRIÇÕES:
- Não aplicar a sensibilidade do mouse diretamente aqui — apenas
  salvar; outro script (CameraZoomController) deve ler o PlayerPrefs
  correspondente ao iniciar. Adicione um comentário explicando isso.
- Comentários em português
- using TMPro; para o Dropdown

FORMATO DE SAÍDA:
Apenas o código C# completo do arquivo SettingsMenuController.cs.
```

---

## SPRINT 4 — Ambientação Urbana & Build (Semanas 7-8)

### 4.1 Script Auxiliar de Props Ambientais (Variação Visual)

```
Crie um script C# para Unity chamado EnvironmentPropRandomizer.cs,
dentro do namespace SniperSim.Utils, para o Sniper Simulator.

CONTEXTO:
Durante o greyboxing do cenário urbano, queremos poder adicionar
pequena variação visual em props repetitivos (ex: janelas, detritos,
placas) sem duplicar prefabs manualmente. Este script fica em cada
prop e, ao iniciar a cena, aplica pequenas variações aleatórias
determinísticas (mesma seed = mesmo resultado, útil para testes).

REQUISITOS FUNCIONAIS:
1. Parâmetros configuráveis via [SerializeField]:
   - bool _randomizeRotationY (padrão true)
   - Vector2 _rotationYRange (padrão -5 a 5 graus, variação sutil)
   - bool _randomizeScale (padrão false)
   - Vector2 _scaleRange (padrão 0.95 a 1.05)
   - bool _useFixedSeed (padrão false)
   - int _fixedSeed (usado apenas se _useFixedSeed = true, para
     resultados reproduzíveis em testes)

2. No Awake():
   - Se _useFixedSeed for true, usar Random.InitState(_fixedSeed)
     combinado com um valor derivado da posição do objeto (para não
     fazer todos os props com o mesmo seed ficarem idênticos), por
     exemplo: Random.InitState(_fixedSeed + transform.position.
     GetHashCode())
   - Aplicar rotação aleatória no eixo Y dentro do range, se habilitado
   - Aplicar escala uniforme aleatória dentro do range, se habilitado

3. Adicionar um método público void Randomize() que refaz a
   randomização manualmente (útil para um botão de Editor futuro)

RESTRIÇÕES:
- Não usar Random.seed (obsoleto), usar Random.InitState
- Comentários em português
- Adicionar [ExecuteAlways] na classe para permitir visualizar o efeito
  no Editor sem precisar dar Play (mas proteja a lógica para não rodar
  em loop infinito — aplique apenas uma vez por chamada explícita, não
  dentro de Update)

FORMATO DE SAÍDA:
Apenas o código C# completo do arquivo EnvironmentPropRandomizer.cs.
```

---

### 4.2 Documentação Técnica Automática (README de Scripts)

```
Com base na lista de scripts abaixo (nomes e responsabilidades), gere
um arquivo README.md em português para a pasta Assets/Scripts/ do
projeto Unity "Sniper Simulator". O README deve servir como índice de
navegação para outros desenvolvedores.

LISTA DE SCRIPTS E RESPONSABILIDADES:
- CameraZoomController.cs (UI/Input) — controla zoom e rotação da câmera
- PlayerInputHandler.cs (Input) — centraliza entradas do jogador
- SniperHUDController.cs (UI) — exibe HUD de distância, zoom, respiração
- GameBootstrap.cs (SceneManagement) — inicializa a cena de gameplay
- WindIndicatorUI.cs (UI) — exibe indicador visual de vento
- MissionData.cs (Data) — ScriptableObject com configuração de fases
- AudioManager.cs (Audio) — singleton de gerenciamento de áudio
- RifleRecoilAnimation.cs (Animation) — animação procedural de recuo
- MissionSelectMenu.cs (UI) — menu de seleção de fase
- ResultScreenController.cs (UI) — tela de vitória/derrota
- SettingsMenuController.cs (UI) — menu de configurações
- EnvironmentPropRandomizer.cs (Utils) — variação visual de props
- ProjectileTrajectory.cs (Physics, gerado separadamente) — física
  balística
- ContinuousRaycastProjectile.cs (Physics, gerado separadamente) —
  detecção de colisão em alta velocidade
- RifleSway.cs (Physics, gerado separadamente) — movimento involuntário
  da mira
- WindSystem.cs (Physics, gerado separadamente) — vento 3D e deflexão
- AggressorAI.cs (AI, gerado separadamente) — comportamento do agressor

FORMATO ESPERADO DO README:
1. Título e uma frase descrevendo o projeto
2. Seção "Estrutura de Pastas" com a árvore de diretórios
3. Uma tabela com colunas: Script | Pasta | Responsabilidade | Depende de
   (preencha "Depende de" com suposições razoáveis com base nos nomes,
   ex: SniperHUDController provavelmente depende de CameraZoomController
   e WindSystem)
4. Uma seção "Convenções de Código" resumindo: namespace raiz SniperSim,
   PascalCase para classes, [SerializeField] private para campos do
   Inspector
5. Uma seção "Como Adicionar um Novo Script" com um passo a passo curto

FORMATO DE SAÍDA:
Apenas o conteúdo do arquivo README.md em Markdown, sem texto antes ou
depois.
```

---

## 📌 Dicas de Uso Prático com Gemini Lite 3.1

1. **Uma tarefa por vez**: não peça dois scripts no mesmo prompt — o Gemini tende a misturar contextos e gerar código inconsistente entre eles.
2. **Sempre cole o Bloco de Contexto Fixo (seção 0)** ao abrir uma nova conversa, ou sempre que perceber que o Gemini "esqueceu" convenções (ex: usar `public` em vez de `[SerializeField] private`).
3. **Depois de gerar o código**, cole ele de volta no Gemini com o prompt: `"Revise este código quanto a: (1) uso correto de UnityEvents, (2) ausência de GetComponent em Update, (3) comentários em português. Aponte problemas, se houver."` — isso funciona como uma segunda checagem simples.
4. **Se o script depender de outro** (ex: HUD depende do CameraZoomController), gere primeiro a dependência e cole o código dela no prompt do dependente, na seção de contexto, para reduzir erros de integração.
5. **Nomes de GameObjects/Prefabs**: os prompts acima assumem nomes específicos (ex: "HUD_Canvas", "Crosshair_Center"). Ajuste-os no prompt antes de enviar se sua hierarquia de cena usar nomes diferentes — é mais barato ajustar o prompt do que corrigir o código depois.
6. **O que NÃO pedir ao Gemini** (reserve para Claude Sonnet): física de trajetória com drag, deflexão de vento acoplada à trajetória, IA de patrulha/perseguição, detecção de dano colateral por raycast, debugging de bugs de sincronização/timing, e qualquer refatoração de arquitetura entre múltiplos scripts.
