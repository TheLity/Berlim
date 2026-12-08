# 🧥 Sistema de Armário — Roblox

Interface idêntica à referência: botões **transparentes**, borda branca fina, texto em maiúsculas com espaçamento, **X** e **lixeira** no canto superior direito, **câmera de frente** para o avatar e **mensagem estilo chat** ao abrir a categoria.

* * *

## 1\. ÁRVORE — o que criar no Explorer

Crie **exatamente** isso (os nomes precisam ser iguais):

```
game
├── ReplicatedStorage
│   ├── WardrobeConfig          ← ModuleScript   (OBRIGATÓRIO)
│   └── WardrobeRemotes         ← Folder         (opcional*)
│       ├── SetItem             ← RemoteEvent    (opcional*)
│       ├── ClearAccessories    ← RemoteEvent    (opcional*)
│       └── ItemChanged         ← RemoteEvent    (opcional*)
│
├── ServerScriptService
│   └── WardrobeServer          ← Script         (OBRIGATÓRIO)
│
└── StarterGui
    └── WardrobeGui             ← ScreenGui      (OBRIGATÓRIO)
        └── WardrobeClient      ← LocalScript    (OBRIGATÓRIO)
```

\* A pasta `WardrobeRemotes` e as 3 RemoteEvents são **criadas automaticamente** pelo `WardrobeServer` se não existirem. Pode deixar o script fazer isso — é mais seguro.

### Passo a passo no Studio

1.  **ReplicatedStorage** → `+` → **ModuleScript** → renomeie para `WardrobeConfig`.
2.  **ServerScriptService** → `+` → **Script** → renomeie para `WardrobeServer`.
3.  **StarterGui** → `+` → **ScreenGui** → renomeie para `WardrobeGui`.
4.  Dentro de `WardrobeGui` → `+` → **LocalScript** → renomeie para `WardrobeClient`.
5.  Cole o conteúdo de cada arquivo `.lua` desta pasta no script correspondente.
6.  Aperte **Play**. A UI aparece sozinha — não precisa montar botão por botão.

* * *

## 2\. ONDE COLOCAR OS IDs

Abra **`ReplicatedStorage.WardrobeConfig`**. Tudo fica lá. Nada de ID fica espalhado nos outros scripts.

### 2.1 Imagens das categorias (os desenhos brancos)

```lua
{
    Id = "Head",
    Type = "Hat",
    Label = "CABEÇA",
    Icon = "rbxassetid://0",   -- ⬅️ IMAGEM DA CATEGORIA CABEÇA (chapéu)
    Message = "> Gorro são bem legais :D",
    ...
}
```

| Categoria | Campo | O que é |
| --- | --- | --- |
| CABEÇA | `Icon` | imagem do chapéu |
| SUPERIOR | `Icon` | imagem da camisa |
| INFERIOR | `Icon` | imagem da calça |

> As imagens são **pintadas de branco automaticamente** (`TintIcons = true`), então pode subir o ícone em qualquer cor — ele vai ficar igual ao da foto.

### 2.2 IDs dos itens (cabeça / camisa / calça)

```lua
Items = {
    { Name = "Gorro",    AssetId = 0, Image = "rbxassetid://0" },
    --                     ⬆️ ID do item        ⬆️ foto do item no card
}
```

-   `AssetId` = ID do **item do catálogo** (chapéu, camisa ou calça).
-   `Image` = ID da **foto** que aparece no card do item.

### 2.3 A mensagem ao abrir a categoria

```lua
Message = "> Gorro são bem legais :D",
```

Cada categoria tem a sua. Troque o texto à vontade — o `>` no começo é o que dá o estilo de chat da imagem.

* * *

## 3\. COMO PEGAR OS IDs DAS IMAGENS

1.  Vá em **create.roblox.com** → **Dashboard** → **Development Items** → **Decals** (ou **Images**).
2.  Faça upload do PNG (fundo transparente, branco ou não — tanto faz).
3.  Copie o número do ID.
4.  Cole como `"rbxassetid://NUMERO"`.

Para os itens do catálogo: abra a página do item na loja, o ID está na URL (`.../catalog/123456789/...`).

* * *

## 4\. O QUE JÁ ESTÁ PRONTO

| Elemento | Comportamento |
| --- | --- |
| **Coluna CABEÇA / SUPERIOR / INFERIOR** | Botões 100% transparentes, borda branca 1.5px, cantos arredondados, texto espaçado |
| **X (fechar)** | Fecha o armário e libera o movimento. Aparece um botão `ARMÁRIO` no canto inferior esquerdo para reabrir |
| **Lixeira** | Remove **todos** os acessórios do personagem |
| **Painel de itens** | Abre ao clicar na categoria, com os cards e os botões **EQUIPAR** / **DESEQUIPAR** |
| **Mensagem** | Aparece em fade ao abrir a categoria, igual ao chat da imagem |
| **Câmera** | Scriptable, posicionada **na frente** do avatar olhando para ele, com suavização |
| **Movimento** | Travado enquanto o armário está aberto (`LockMovement = true`) |
| **Servidor** | Valida tudo, aplica via `HumanoidDescription`, mantém o estado ao renascer |

**Fluxo de uso:** clica na categoria → aparece a mensagem → clica no item (fica com borda destacada) → **EQUIPAR**. Para tirar: **DESEQUIPAR**.

* * *

## 5\. AJUSTES RÁPIDOS (em `Config.Settings`)

| Ajuste | O que faz |
| --- | --- |
| `CameraDistance = 8` | Aproxima/afasta a câmera |
| `CameraHeightOffset = 0.2` | Sobe/desce a câmera |
| `CameraFocusOffset = -0.8` | Para onde a câmera olha (0 = cabeça) |
| `CategoryButtonWidth/Height` | Tamanho dos botões de categoria |
| `CategoryMarginLeft = 36` | Distância da borda esquerda |
| `StrokeTransparency = 0.25` | Deixa a borda mais forte ou mais fraca |
| `LetterSpacing = true` | Espaçamento entre letras (false = texto normal) |
| `TextColor` | Cor do texto (branco por padrão, como na imagem) |
| `LockMovement = false` | Libera o jogador andar com o armário aberto |
| `MessageDuration = 4` | Tempo da mensagem na tela |

* * *

## 6\. AVISOS IMPORTANTES

1.  **Chapéus (categoria CABEÇA):** o Roblox exige que o acessório seja **gratuito / público** ou pertença ao dono do jogo para ser aplicado. Se o `ApplyDescription` recusar, o script já tem um **fallback** via `InsertService` — mas o asset precisa ser público. Se aparecer `> Não foi possível equipar esse item`, é isso.
2.  **Camisas e calças** funcionam com qualquer ID público do catálogo.
3.  **Não renomeie** `WardrobeConfig`, `WardrobeRemotes`, `SetItem`, `ClearAccessories`, `ItemChanged` — os scripts procuram por esses nomes.
4.  O `WardrobeClient` **monta toda a UI por código**. Não crie botões na mão dentro do ScreenGui: se criar, eles vão duplicar.

* * *

## 7\. TESTE RÁPIDO

1.  Play no Studio.
2.  A câmera já deve estar de frente para o avatar.
3.  Clique em **CABEÇA** → a mensagem `> Gorro são bem legais :D` aparece.
4.  Clique em um item → **EQUIPAR**.
5.  Clique na **lixeira** → os acessórios somem.
6.  Clique no **X** → o armário fecha e aparece o botão **ARMÁRIO** no canto inferior esquerdo.