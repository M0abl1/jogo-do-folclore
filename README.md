# 🌳 Jogo do Folclore

Jogo de plataforma 2D feito em Godot 4, com temática do folclore brasileiro: o jogador controla um curumim pela floresta e enfrenta soldados inimigos.

<p align="center">
  <img src="docs/gameplay.png" alt="Curumim na fase da floresta" width="720"/>
</p>

## Funcionalidades

- Movimento lateral, pulo e ataque corpo a corpo com hitbox própria
- Sistema de vidas (3) com sinal `saude_mudou` para a interface
- Inimigos que patrulham, viram ao encontrar parede ou abismo e têm animação de morte
- Zona de morte ao cair da plataforma e reinício da fase
- Duas cenas de fase montadas com TileMap (`demofloresta.tscn` e `fase_1.tscn`)

## Controles

| Tecla | Ação |
|---|---|
| `A` / `D` | Andar para a esquerda / direita |
| `Espaço` | Pular |
| `K` | Atacar |

## Tecnologias

- [Godot Engine 4.4](https://godotengine.org/) (renderizador Forward+)
- GDScript

## Como executar

1. Instale o [Godot 4.4](https://godotengine.org/download) (versão padrão, sem .NET).
2. Clone o repositório e, no Godot, clique em **Importar** e selecione o arquivo `project.godot`.
3. Pressione **F5** para jogar. A cena inicial é `demofloresta.tscn`.

## Estrutura

```
assets/
  cenario/     fundo e tilesets da floresta
  hud/         elementos de interface
  inimigos/    spritesheets do soldado
  personagem/  spritesheets do curumim
curumin.gd     movimento, ataque e vidas do jogador
soldado.gd     patrulha, dano e morte do inimigo
hud.gd         contador de vidas (cena hud.tscn ainda não adicionada às fases)
demofloresta.gd zona de morte da fase
```

## Autores

- [Moab Lima](https://github.com/M0abl1)
- [Carlos Segundo](https://github.com/C4rloSegundo)

Fonte pixel art: [m5x7](https://managore.itch.io/m5x7), de Daniel Linssen.

## Licença

O código-fonte (scripts `.gd` e cenas) está sob a licença [MIT](LICENSE). Assets de terceiros, como a fonte m5x7, seguem as licenças dos respectivos autores.
