# Como Usar Imagens das Fases no Código + Integrar no Unity

**Este documento cobre:**
1. Como estruturar imagens para melhor análise da IA
2. Como integrar imagens no jogo (UI, menus de mapa)
3. Como referenciar imagens no código C#
4. Exemplos práticos

---

## 📐 Estruturando Imagens para a IA Entender Melhor

### Padrão: Vista Top-Down com Anotações

```
Exemplo visual (texto ASCII):

    FASE 1 — Stand de Tiro
    =====================
    
    [ATIRADOR]
         ↓ (seta indicando campo de visão)
    ........ (linhas pontilhadas = 100m)
    ........ (linhas pontilhadas = 200m)
    [ALVO] ← 150m
    
    Vento: nulo
    Tempo: 120s
    Civis: 0
```

### Padrão: Vista Isométrica (Mais Realista)

```
    FASE 2 — Refém Urbano
    ====================
    
    [ATIRADOR] 
          ╱╲
         ╱  ╲ (ângulo de visão)
        ╱    ╲ [PRÉDIO]
       ╱      ╲___[ALVO]
      ╱           
    [CIVIL_01]  [CIVIL_02]
    
    Escala: 1 square = 50m
    Distância: 300m
    Vento: → (direita) 8 m/s
```

### Exemplo de Imagem "Pronta" que Você Manda para Gemini

```
Imagine que você use Figma/Paint/até papel fotografado:

┌─────────────────────────────────────────────────┐
│  FASE 3 - Sombra em Movimento                   │
├─────────────────────────────────────────────────┤
│                                                  │
│    [ATIRADOR]  (posição fixa, topo-esquerda)   │
│         |                                        │
│      400m (distância inicial)                   │
│         |                                        │
│    ┌────┴────────────────────────┐              │
│    │  [AGRESSOR]                 │ início 400m  │
│    │      ↓ (movimento)           │              │
│    │      ↓ (linear, para baixo)  │              │
│    │  [CIVIL_01]  [CIVIL_02]      │              │
│    │      ↓                       │              │
│    │   [FIM] ← 100m (final)      │              │
│    └────────────────────────────┘              │
│                                                  │
│  Vento: ← (esquerda) 12 m/s                    │
│  Velocidade agressor: 2.5 m/s                  │
│  Tempo de travessia: ~120s                     │
│                                                  │
└─────────────────────────────────────────────────┘
```

---

## 🖼️ Tipos de Anotações que a IA Consegue Ler

### ✅ A IA Consegue Extrair (Fácil):
- Posições de objetos (x, y, z relativo)
- Distâncias em metros (100m, 200m, 300m anotadas)
- Direções (setas desenhadas)
- Intensidades (números escritos: "8 m/s", "2.5 m/s")
- Cores para diferenciar (vermelho = alvo, azul = civil, verde = atirador)
- Nomes anotados (ATIRADOR, ALVO, CIVIL_01, etc)

### ⚠️ A IA Tem Dificuldade (Pode Pedir Confirmação):
- Formas muito complexas (use shapes simples: círculos, retângulos)
- Muitos detalhes (use apenas o essencial)
- Handwriting muito cursiva (escreva em block ou use texto)
- Imagem muito pequena (<800px de largura)

### ❌ A IA Não Consegue:
- Ler dados de tabelas (copie como texto no prompt)
- Interpretar gráficos complexos (descreva no texto em vez disso)
- Ver valores dentro de pequenos campos (escreva maior)

---

## 🎨 Template Recomendado: Usando Figma (Grátis)

Se quiser qualidade profissional, use Figma (grátis em figma.com):

### Passo-a-Passo:

1. **Crie um arquivo novo** no Figma
2. **Use o template "Board"** (tela 1920x1080)
3. **Desenhe sua fase**:
   - Crie círculos para atirador/alvo/civis (formas básicas)
   - Use linhas para trajetórias (pen tool)
   - Escreva anotações (text tool)
   - Use cores: verde=atirador, vermelho=alvo, azul=civil, amarelo=vento
4. **Exporte como PNG** (File → Export)
5. **Envie para Gemini** com o prompt

### Exemplo Figma Pronto para Copiar (Texto ASCII):

```
┌──────────────────────────────────────┐
│ FASE 1 - Stand de Tiro               │
├──────────────────────────────────────┤
│                                      │
│ [●] ATIRADOR (verde)                │
│     |                                │
│     | 150m                          │
│     |                                │
│ [●] ALVO (vermelho)                 │
│                                      │
│ Vento: NULO                          │
│                                      │
└──────────────────────────────────────┘
```

---

## 💻 Integrando Imagens no Código C#

### Caso 1: Usar Imagem como Background no Menu de Fase

```csharp
// MissionSelectMenuWithImages.cs
using UnityEngine;
using UnityEngine.UI;

namespace SniperSim.UI
{
    public class MissionSelectMenuWithImages : MonoBehaviour
    {
        [System.Serializable]
        public struct MissionVisual
        {
            public MissionData missionData;
            public Sprite missionPreviewImage;  // A imagem que você criou
            public string missionMapDescription; // Descrição textual
        }

        [SerializeField] private MissionVisual[] _missions;
        [SerializeField] private Image _selectedMissionPreview;
        [SerializeField] private Text _selectedMissionDescription;

        public void OnMissionButtonClicked(int index)
        {
            if (index >= 0 && index < _missions.Length)
            {
                // Mostra a imagem da fase
                _selectedMissionPreview.sprite = _missions[index].missionPreviewImage;
                _selectedMissionDescription.text = _missions[index].missionMapDescription;
            }
        }
    }
}
```

**No Inspector do Unity**:
1. Array _missions com tamanho 3
2. Para cada índice, arraste:
   - MissionData asset (Fase 1, 2, 3)
   - Sprite da imagem (PNG convertida em Sprite)
   - Descrição (texto)

---

### Caso 2: Usar Imagem como Mapa Tático (Mostra Civis/Alvo)

```csharp
// TacticalMapDisplay.cs
using UnityEngine;
using UnityEngine.UI;

namespace SniperSim.UI
{
    public class TacticalMapDisplay : MonoBehaviour
    {
        [SerializeField] private Image _mapImage;
        [SerializeField] private Canvas _tacticalOverlay; // Canvas com Civis/Alvo
        [SerializeField] private MissionData _currentMission;

        public void DisplayMissionMap(MissionData mission)
        {
            // Atualiza a imagem de fundo do mapa
            // (você precisa ter salvado a sprite da imagem no asset)
            
            _mapImage.sprite = Resources.Load<Sprite>(
                $"Maps/Mission_{mission.missionIndex}");
            
            _currentMission = mission;
            
            // Chama método que posiciona civis/alvo sobre a imagem
            UpdateTacticalOverlay();
        }

        private void UpdateTacticalOverlay()
        {
            // Limpa overlay anterior
            foreach (Transform child in _tacticalOverlay.transform)
            {
                Destroy(child.gameObject);
            }

            // Cria marcadores para civis (se houver)
            // (código para ler CivilSpawnerConfig e desenhar pontos)
        }
    }
}
```

---

### Caso 3: Converter Imagem para Dados (Waypoints, Posições)

```csharp
// ImageToSpawnData.cs
// Este é um script EDITOR, roda apenas no Editor do Unity

#if UNITY_EDITOR
using UnityEditor;
using UnityEngine;

namespace SniperSim.EditorTools
{
    public class ImageToSpawnDataConverter : EditorWindow
    {
        private Texture2D _missionImage;
        private float _pixelToMeterScale = 0.1f; // 1 pixel = 0.1m

        [MenuItem("SniperSim/Tools/Image to Spawn Data")]
        public static void ShowWindow()
        {
            GetWindow<ImageToSpawnDataConverter>("Mission Image Converter");
        }

        private void OnGUI()
        {
            GUILayout.Label("Converter de Imagem de Fase para Spawn Data");
            
            _missionImage = (Texture2D)EditorGUILayout.ObjectField(
                "Mission Image",
                _missionImage,
                typeof(Texture2D),
                false);
            
            _pixelToMeterScale = EditorGUILayout.FloatField(
                "Pixel to Meter Scale",
                _pixelToMeterScale);

            if (GUILayout.Button("Gerar Spawn Points", GUILayout.Height(40)))
            {
                if (_missionImage != null)
                {
                    GenerateSpawnPointsFromImage();
                }
                else
                {
                    EditorUtility.DisplayDialog("Erro", 
                        "Selecione uma imagem primeiro", "OK");
                }
            }
        }

        private void GenerateSpawnPointsFromImage()
        {
            // Este é um exemplo simplificado
            // Na prática, você usaria processamento de imagem (pixel detection)
            // ou, mais fácil: envie a imagem para Gemini e peça coordenadas,
            // depois copie-e-cole aqui
            
            EditorUtility.DisplayDialog("Info",
                "Envie a imagem para Gemini e peça:\n" +
                "\"Vendo a imagem, quais são as coordenadas dos civis/alvo?\"" +
                "\nDepois copie-e-cole as coordenadas aqui para converter.",
                "OK");
        }
    }
}
#endif
```

---

## 📁 Estrutura de Pastas Recomendada para Imagens

```
Assets/
├── Sprites/
│   └── Missions/
│       ├── Phase1_StandRange.png (ou .psd)
│       ├── Phase2_Urban.png
│       ├── Phase3_Movement.png
│       └── UI_MissionSelect_Background.png
├── Resources/
│   └── Maps/
│       ├── Mission_1.png
│       ├── Mission_2.png
│       └── Mission_3.png
└── Scripts/
    ├── UI/
    ├── Data/
    └── EditorTools/
```

**No Unity**:
- Salve as imagens em `Assets/Sprites/Missions/`
- Configure cada imagem como:
  - **Texture Type**: Sprite (2D and UI)
  - **Sprite Mode**: Single
  - **Filter Mode**: Point (para pixel art) ou Bilinear (para suave)

---

## 🔄 Workflow Completo com Imagens + Gemini + Unity

### Dia 1: Criar Imagens + Gerar Código

```
1. Você cria imagem da Fase 1 (Figma/Paint/papel + foto)
   └─ Salva como PNG em "Fase1.png"

2. Envia para Gemini + Prompt de Fase 1
   └─ "Vejo a imagem anexada, gera MissionData..."

3. Gemini retorna código:
   └─ CreatePhase1() com valores específicos da imagem

4. Você copia o código, cria arquivo MissionData_Phase1.cs
   └─ Salva em Assets/Scripts/Data/

5. Você também salva a imagem em Assets/Sprites/Missions/Phase1.png
```

### Dia 2: Integrar no Unity

```
1. No Unity, você cria um ScriptableObject asset:
   └─ Right-click → Create → SniperSim → Mission Data
   └─ Seleciona, preenche com valores do código gerado (ou arrasta o script)

2. Se quiser usar a imagem no menu:
   └─ Arrasta Fase1.png para o campo "missionPreviewImage" no Inspector

3. Play mode na cena MissionSelect
   └─ Clica no botão de Fase 1
   └─ Vê a imagem aparecer como preview ✅

4. Play mode na cena Gameplay
   └─ Spawns estão nas posições corretas conforme a imagem? ✅
```

---

## 💡 Dicas Finais

### Dica 1: Validar Posições Visualmente
Após gerar código com imagem, faça isto no Unity:

```csharp
// No seu scene, cria um GameObject vazio com este script
public class VisualValidation : MonoBehaviour
{
    public Transform[] spawnPoints; // Arraste aqui todos os spawns
    
    // No Scene view, vê gizmos de cada spawn
    private void OnDrawGizmos()
    {
        foreach (var point in spawnPoints)
        {
            Gizmos.color = Color.green;
            Gizmos.DrawWireSphere(point.position, 1f);
            Gizmos.color = Color.white;
            Gizmos.DrawLine(point.position, point.position + point.forward * 5f);
        }
    }
}
```

Compare visualmente com a imagem: "Os gizmos verde correspondem aos pontos na minha imagem?"

### Dica 2: Usar Imagem como Grid/Overlay
Se sua imagem tem um grid (100m x 100m), use como referência:

```
Imagem mostra:
- Grid 10x10 (cada célula = 100m)
- Atirador em (1, 1)
- Alvo em (3, 1)
- Civil em (3.5, 1.5)

Código:
- Atirador: Vector3(0, 0, 0) // origem
- Alvo: Vector3(300, 0, 0) // 3 células = 300m
- Civil: Vector3(350, 0, 150) // 3.5 x 1.5 células = (350, 150)
```

### Dica 3: Screenshot Automático de Configuração
Após montar tudo, tire um print do Scene view e compare com a imagem original:

```
Se print atual == imagem original
  → ✅ Configuração está 100% correta
Senão
  → ⚠️ Precisa ajustar, Gemini pode ter interpretado errado
```

---

## 🎯 Resultado

Após este workflow, você tem:

- ✅ **Imagens bem estruturadas** que a IA consegue entender
- ✅ **Código gerado específico** para cada fase (não genérico)
- ✅ **Integração visual no jogo** (menus, mapas, previews)
- ✅ **Validação fácil** comparando scene com imagem original

**Tempo total por fase**: ~30-45 minutos (imagem + Gemini + integração Unity)
