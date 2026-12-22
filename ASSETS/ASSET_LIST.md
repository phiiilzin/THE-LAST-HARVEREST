# The Last Harvest — Lista de assets

**Projeto:** The Last Harvest  
**Engine:** Godot 4.8  
**Formato preferido:** GLB/glTF; FBX/OBJ quando necessário  
**Estilo:** horror rural PS1/PSX, baixa poligonagem, texturas pequenas e filtragem nearest  
**Regra:** priorizar assets gratuitos, compatíveis com Godot e leves para Android.

> Este arquivo é um catálogo de fontes e licenças. Os links levam às páginas oficiais dos criadores. Um asset ser gratuito para usar no jogo não significa que seus arquivos possam ser republicados dentro deste repositório ou de um ZIP. Por isso, os arquivos binários não são copiados para cá sem permissão explícita de redistribuição.

## 1. Cenário da fazenda

| Prioridade | Asset | Conteúdo / uso | Preço / licença | Link |
|---|---|---|---|---|
| Principal (amostra gratuita) | PSX Horror Farm Kit Free — heyheythere | 15 peças para cozinha/fazenda, paredes, janela, porta, fogão, pia e armários; GLB/FBX/OBJ e addon Godot. A versão completa é paga. | Amostra gratuita; CC BY 4.0. Dar crédito ao criador. | https://heyheythere.itch.io/psx-horror-farm-kit-free |
| Interior complementar | PSX Horror Interior LITE — Avianda | 10 modelos de casa: parede, piso, sofá, geladeira, vaso sanitário, luminária, criado-mudo, caneca, VHS e telefone. | Gratuito; uso pessoal/comercial permitido. Não redistribuir os arquivos do pack. | https://avianda.itch.io/psx-interior-lite |
| Props de terror | PSX Horror Props — Free Sampler — bitkiln | 10 props, incluindo cama hospitalar, caixote, tambor, cadeira, geladeira, vela, TV CRT, chave, cerca e lápide; GLB/OBJ e demo Godot 4. | Gratuito para uso comercial; redistribuição dos arquivos não presumida. Manter os arquivos fora do ZIP até confirmar os termos completos. | https://bitkiln.itch.io/psx-horror-props-free |

## 2. Milharal, plantações e vegetação

| Prioridade | Asset | Conteúdo / uso | Preço / licença | Link |
|---|---|---|---|---|
| Referência principal | PSX Farm & Cornfield — Antahonist | 73 modelos; milho em 7 estágios, fileiras modulares de 2 m, outras plantações, fardos, cercas, espantalho, árvores e vegetação. Animação Wind e demo Godot 4. | Pago (preço exibido na consulta: US$ 4,79 em promoção). Uso em jogos permitido; não revender os modelos. | https://antahonist.itch.io/psx-farm-cornfield-73-low-poly-3d-models |
| Alternativa gratuita | Crop Field — Poly Molly | Campo modular com opção de milho, trigo e outras plantações; GLB gratuito, 1.330 tris. | Gratuito; uso comercial permitido pela licença Poly Molly Free. | https://polymolly.dev/model/crop-field |

**Requisito de montagem:** o milharal deve formar fileiras densas e contínuas, com espaçamento regular e caminhos jogáveis. Evitar plantas isoladas e grandes vazios artificiais.

## 3. Animais

| Prioridade | Asset | Conteúdo / uso | Preço / licença | Link |
|---|---|---|---|---|
| Recomendado | Low-Poly Animated Farm Animals — Left It Running | Starter gratuito com vaca, porco e galinha; animações Idle, Walk, Eat e Call. | Starter gratuito; CC0. | https://leftitrunning.itch.io/animated-farm-animals |
| Alternativa PSX | PSX Farm Animals — Free Sample — Chucky Assets | Uma galinha PS1 animada, com Walk, Run, Idle, Peck e Flap. | Gratuito para uso em jogos comerciais e não comerciais; não redistribuir os arquivos. | https://chuckyassets.itch.io/psx-farm-animals-free-sample |

## 4. Veículo

| Prioridade | Asset | Conteúdo / uso | Preço / licença | Link |
|---|---|---|---|---|
| Recomendado para protótipo | Pickup Truck — Poly Molly | Caminhonete GLB leve (2.784 tris); capô abre até 60° e mostra o motor; portas e tampa traseira também abrem. Permite aparência desgastada e diferentes configurações. | GLB gratuito; uso comercial permitido pela Poly Molly Free License. | https://polymolly.dev/model/pickup-truck |

**Requisito de jogo:** usar o capô aberto/fechado na sequência de pane e reparo. Conferir escala, pivô, colisões e animações ao importar para Godot.

## 5. Ferramentas e objetos de manutenção

Precisamos de objetos de manutenção que façam sentido na história: chave de roda, caixa de ferramentas, lanterna, peças do veículo e itens de reparo. Selecionar cada objeto individualmente e verificar licença e adequação antes de adicioná-lo. Não importar pacotes inteiros sem revisar seu conteúdo.

## 6. Estrutura de pastas prevista

```text
Assets/
├── Environment/
│   ├── FarmKit/
│   ├── HouseInterior/
│   ├── Barn/
│   ├── Cornfield/
│   ├── GroundAndVegetation/
│   └── Props/
├── Animals/
│   ├── Cow/
│   ├── Pig/
│   └── Chicken/
├── Vehicles/
│   └── Pickup/
├── Maintenance/
│   └── RepairProps/
├── Materials/
└── Licenses/
    ├── CREDITS.md
    └── LICENSES.md
```

## 7. Regras de importação e validação

- Preferir GLB/glTF para Godot 4.8.
- Preservar os arquivos de licença e créditos junto dos assets.
- Não substituir a geometria de uma casa por um bloco oco: interiores devem ser acessíveis e conectados por portas e corredores.
- Conferir escala, pivôs, colisões, materiais, animações e desempenho no Android.
- Não adicionar um asset ao projeto até abrir o modelo e conferir se ele corresponde à descrição.
- Manter os assets originais separados dos arquivos convertidos ou otimizados.
- Assets com proibição de redistribuição devem ser baixados pelo usuário diretamente da página oficial e adicionados localmente ao projeto; o repositório pode guardar este catálogo e os créditos, não cópias dos arquivos.

## 8. Estado atual

- [x] Fontes iniciais pesquisadas e registradas.
- [x] Licenças e limitações de redistribuição anotadas quando disponíveis.
- [ ] Baixar os arquivos nas páginas oficiais.
- [ ] Conferir cada arquivo e sua licença dentro do ZIP original.
- [ ] Importar no Godot 4.8 e validar os modelos.
- [ ] Registrar créditos finais em `Assets/Licenses/CREDITS.md`.

Última atualização: 22/12/2026.
