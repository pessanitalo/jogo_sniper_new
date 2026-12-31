# Prompts para Gemini com Imagens — Fases do Sniper Simulator

**Objetivo**: Gerar configurações de fases + código específico olhando imagens de referência (wireframes, mapas, screenshots).

**Como usar**:
1. Prepare a imagem da fase (veja os tipos recomendados abaixo)
2. Copie o bloco de contexto fixo (veja seção 0)
3. Cole o prompt ESPECÍFICO para a sua fase
4. **ANEXE A IMAGEM** no Gemini (clique no ícone de clip)
5. Envie tudo junto

---

## 0. Bloco de Contexto Fixo (SEMPRE cole antes de qualquer prompt de fase)

```
CONTEXTO DO PROJETO — Sniper Simulator

Convenções:
- C#, namespace SniperSim
- ScriptableObjects para MissionData (já existe)
- Campos serializados com [SerializeField] private
- Comentários em português
- Distâncias em metros, tempos em segundos, velocidades em m/s

Scripts relacionados já existentes:
- ProjectileTrajectory.cs (física)
- ContinuousRaycastProjectile.cs (raycast)
- RifleSway.cs (sway)
- WindSystem.cs (vento 3D)
- AggressorAI.cs (IA do agressor)

Você VÊ a imagem anexada desta fase.
Não gere código genérico — gere específico para esta fase e esta imagem.

Confirme que entendeu e viu a imagem antes de gerar código.
```

---

## FASE 1: Stand de Tiro — Alvo Parado a 150m

### Tipo de Imagem Esperada:
Uma vista top-down simples mostrando:
- Um ponto representando a posição do atirador (seu ponto de visão)
- Um marcador/alvo a 150 metros de distância
- Sem obstáculos entre eles
- Sem civis
- A direção do vento (opcional, mas ajuda)

### Prompt com Imagem:

```
CONTEXTO (já compartilhado acima):
[Cole o bloco de contexto fixo aqui]

TAREFA: Gerar MissionData ScriptableObject para FASE 1

Vejo a imagem anexada que mostra o layout desta fase.

Com base NA IMAGEM:
1. Identifique a distância do alvo (deve ser ~150m conforme projeto, mas
   se a imagem mostrar outro valor, ADAPTE)
2. Confirme se há civis (vejo algum na imagem? sim/não?)
3. Confirme se o alvo está parado ou em movimento
4. Note a direção do vento (se houver vetor desenhado)

Agora, gere um script C# que cria este ScriptableObject MissionData:

Requisitos:
- Nome da classe: MissionData (já existe, apenas gere os VALORES iniciais)
- Método ou constructor que retorna uma instância configurada para
  FASE 1, com valores ESPECÍFICOS baseados na imagem:
  
  missionName = "Fase 1 - Stand de Tiro"
  missionDescription = [descrever baseado na imagem]
  targetDistanceMeters = [VALOR DA IMAGEM, não genérico]
  targetIsMoving = [true/false, baseado na imagem]
  windSpeedMin = 0
  windSpeedMax = 0
  timeLimitSeconds = 120
  maxCiviliansInScene = 0
  
  + outros campos relevantes

Gere APENAS o método/função que cria/configura MissionData para Fase 1,
sem recriar a classe MissionData inteira.

Formato: função estática public static MissionData CreatePhase1() que
retorna uma MissionData totalmente preenchida.
```

---

## FASE 2: Refém Urbano — Alvo Parado a 300m, com Civis

### Tipo de Imagem Esperada:
Uma vista top-down ou isométrica mostrando:
- Posição do atirador
- Posição do alvo/refém (parado)
- 2-3 pontos representando civis e suas posições relativas
- Estruturas/prédios como obstáculos
- Indicação de direção e intensidade do vento
- Markings de distância (100m, 200m, 300m)

### Prompt com Imagem:

```
CONTEXTO (já compartilhado acima):
[Cole o bloco de contexto fixo aqui]

TAREFA: Gerar MissionData + Spawn Points para FASE 2

Vejo a imagem anexada desta fase urbana.

Com base NA IMAGEM, extraia:
1. Distância do alvo (deve ser ~300m, confirme na imagem)
2. Quantos civis estão visíveis e em quais posições relativas?
   (ex: "1 civil à direita a 50m", "1 civil atrás a 80m")
3. O alvo está parado ou em movimento? Se em movimento, qual padrão?
4. Qual é a direção do vento? (identifique do vetor na imagem, se houver)
5. Qual é a intensidade do vento? (fraco <5m/s, moderado 5-12, forte >12)

Gere DOIS arquivos C# entrelaceados:

ARQUIVO 1: MissionData para Fase 2
- Função estática public static MissionData CreatePhase2()
- Com valores ESPECÍFICOS extraídos da imagem, NÃO genéricos

ARQUIVO 2: ScriptableObject de spawn points dos civis
- Crie uma classe [System.Serializable] CivilSpawnData contendo:
  Vector3 spawnPosition
  string civilName (ex: "Civilian_01")
- Crie uma classe CivilSpawnerConfig : ScriptableObject com um array
  CivilSpawnData[] civilians
- Preencha o array com as posições DOS CIVIS QUE VOCÊ VÊ NA IMAGEM,
  convertendo as posições relativas em coordenadas de mundo estimadas
  (ex: se vê um civil a 50m à direita, calcule
  new Vector3(50, 0, 0) relativo ao atirador, depois ao alvo, etc —
  use como estimativa)

Formatos: ambos os scripts completos, prontos para salvar.
```

---

## FASE 3: Sombra em Movimento — Alvo em Deslocamento a 400m

### Tipo de Imagem Esperada:
Uma vista top-down com:
- Posição do atirador (fixo)
- CAMINHO/TRAJETÓRIA do agressor desenhado (setas, linhas)
- Pontos de passagem importantes (marcos de distância)
- Posições de civis
- Indicação de vento
- Velocidade estimada (se indicada)

### Prompt com Imagem:

```
CONTEXTO (já compartilhado acima):
[Cole o bloco de contexto fixo aqui]

TAREFA: Gerar MissionData + Caminho de Movimento para FASE 3

Vejo a imagem anexada desta fase com movimento.

Com base NA IMAGEM, extraia:
1. Qual é a trajetória do agressor? Começa onde, passa por quais marcos,
   termina onde? (identifique as coordenadas relativas na imagem)
2. A distância INICIAL do agressor é ~400m? (confirme na imagem)
3. Quantos civis estão presentes e onde?
4. Qual padrão de movimento? Linear (linha reta), ZigZag, Patrulha?
5. Velocidade estimada do agressor (como fração de m/s, ex: 2 m/s =
   andar lento, 4 m/s = trote)
6. Vento: direção e intensidade?

Gere TRÊS partes:

PARTE 1: MissionData para Fase 3
- Função public static MissionData CreatePhase3()
- targetDistanceMeters = [INICIAL, da imagem]
- targetMovementPattern = [Linear / ZigZag / Patrulha]
- targetMovementSpeed = [VALOR DA IMAGEM em m/s]
- windSpeedMin/windSpeedMax = [BASEADO NA IMAGEM]

PARTE 2: Waypoints do Agressor
- Classe [System.Serializable] PathWaypoint contendo:
  Vector3 position
  float timeToReachSeconds
- Classe AggressorPathConfig : ScriptableObject com array
  PathWaypoint[] waypoints
- Preencha os waypoints OBSERVANDO A IMAGEM:
  Comece na posição inicial, vá para cada marco indicado, termine no
  final. Estime os tempos baseado na velocidade.

PARTE 3: Spawn Points dos Civis
- Classe CivilSpawnData com:
  Vector3 spawnPosition
  string civilName
- Array preenchido com posições DOS CIVIS NA IMAGEM

Formatos: três scripts/classes prontos para salvar.
```

---

## 🎯 Checklist: Como Preparar Imagens para Máxima Qualidade

### Antes de Enviar Imagem + Prompt:

- [ ] **Resolução**: Mínimo 1280x720, máximo 1920x1080 (tamanho legível mas não pesado)
- [ ] **Clareza**: Sem distorções, sem blur. Se tirou print, use zoom se preciso
- [ ] **Informações visíveis**:
  - [ ] Atirador marcado (ponto/círculo)
  - [ ] Alvo marcado (ponto/círculo diferente)
  - [ ] Civis marcados (se houver)
  - [ ] Distâncias anotadas (100m, 200m, etc)
  - [ ] Direção do vento (seta + número m/s, se houver)
  - [ ] Caminho do agressor (linha/trajetória, se for fase com movimento)
- [ ] **Anotações**: Se possível, anote valores (distâncias, velocidades) na imagem mesmo, facilita a IA entender
- [ ] **Formato**: PNG (melhor que JPG)
- [ ] **Descrição**: No prompt, sempre diga "Vejo a imagem anexada" para confirmar que upload funcionou

### Exemplo de Imagem Bem Preparada:
```
Fase 2 - Refém Urbano (imagem anotada):

[Desenho Top-Down]
   ATIRADOR
      |
   150m de prédio
      |
    [ALVO] — 300m total
      |
   [Civis] à 50m esquerda
   [Prédio] bloqueia diagonal
   
   Vento: → (seta para direita) 8 m/s
   
PNG, 1600x900, claro e legível
```

---

## 🚀 Ordem Recomendada de Geração

1. **Fase 1 (mais simples)**: Teste o workflow com a fase mais basic
   - Gere imagem simples (até no papel, fotografe)
   - Use prompt de Fase 1
   - Valide que o código gerado funciona
   
2. **Fase 2**: Addição de civis e vento
   - Imagem mais complexa
   - Teste se Gemini consegue posicionar civis corretamente baseado na imagem
   
3. **Fase 3**: Movimento e trajetória
   - Imagem com caminho desenhado
   - Teste se os waypoints fazem sentido visualmente

---

## 💡 Dicas Específicas do Workflow

### Dica 1: Se a IA "não vir" a imagem corretamente
```
Se Gemini disser "Não consigo ver a imagem" ou ignorar detalhes:

1. Certifique-se que o upload funcionou (vê miniatura na interface?)
2. Reenvie com prompt mais descritivo:
   "Vejo a imagem anexada. Ela mostra [DESCREVA EM TEXTO MESMO]:
   - Atirador no canto inferior esquerdo
   - Alvo a 150m de distância no topo
   - Sem obstáculos
   - Agora, gera o código..."
```

### Dica 2: Combinar Imagem + Código Anterior
```
Se você já tem um MissionData parcial que quer ajustar baseado na imagem:

Prompt:
"Vejo a imagem anexada da fase.
Aqui está meu código anterior [COLE CÓDIGO]:

public static MissionData CreatePhase2() {
    ...
}

Olhe para a imagem e ajuste:
1. A distância do alvo
2. As posições dos civis (vejo 3 na imagem, mas tem 2 no código)
3. O vento (imagem mostra 10 m/s, código tem range genérico)

Retorne o código corrigido."
```

### Dica 3: Validar Convertendo Imagem em Coordenadas
```
Se a IA gerar waypoints ou posições:

Prompt de validação:
"Vejo a imagem. Você gerou estes waypoints:
[COLE OS WAYPOINTS]

Estão corretos quando miro na imagem? 
Se não, corrija as posições (Vector3) de modo que coincidam
visualmente com o caminho desenhado."

IA consegue comparar código com imagem e corrigir.
```

---

## 📋 Template Básico para Criar Imagens de Fase

Se você não tiver Figma/ferramenta, use este template no Unity mesmo:

```
1. Abra a cena de Gameplay no Unity
2. Mude para Vista Top-Down (Scene view)
   - Pressione Numpad 7 para vista de topo
   - Zoom para encaixar a área de jogo
3. Selecione GameObjects importantes (Atirador, Alvo, Civis)
   - Colorir diferentes (gizmos)
   - Anotação de distâncias com TextMesh
4. Tire Print Screen (PrintScreen ou Shift+F12)
5. Cole em Paint/Figma, anote valores
6. Salve como PNG
7. Envie para Gemini
```

---

## ✅ Resultado Final

Com este workflow, você terá:

- ✅ **Fase 1**: MissionData configurado
- ✅ **Fase 2**: MissionData + CivilSpawnerConfig
- ✅ **Fase 3**: MissionData + AggressorPathConfig + CivilSpawnerConfig

Tudo **específico para as imagens que você criou**, não genérico.

Tudo **pronto para arrastar para o Unity** e testar.

---

## 🎮 Próximo Passo

Após gerar os arquivos com imagens:

1. Salve os ScriptableObjects (MissionData, CivilSpawnerConfig, etc)
   como assets no Editor do Unity
2. Crie uma cena de teste simples com:
   - Atirador (câmera)
   - Alvo (cube/sphere)
   - Civis (spawners)
   - Agressor (se movimento)
3. Arraste os assets gerados para os campos no Inspector
4. Play mode + valide se tudo está nos lugares certos conforme a imagem

**Se funcionar**: Parabéns, você tem a fase viva! 🎯
