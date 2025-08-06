# Sobre a classe Texture
Uma textura é, em sua essência, um elemento <img> do HTML. Na LeoEngine, tudo que precisa ser exibido na tela de forma não-dinâmica necessita de uma Sprite e ela, por sua vez, precisa de uma textura para ser exibida. Como resultado, é obrigatório que uma textura, ao ser criada, aponte para o caminho de um arquivo de imagem no projeto.

A imagem da textura em si pode ser composta por uma única imagem, isto é, dedicada a uma sprite específica, ou pode ser um atlas com várias imagens. Neste segundo caso, sempre que uma Sprite é chamada para ser exibida através da função drawSprite(), a mesma exibirá uma parte da Textura.

## Chamada
| Argumento | Tipo | Descrição |
| --- | --- | --- |
| imagem | String | O caminho de um arquivo de imagem no projeto |

# Conteúdo
| Atributo | Tipo | Descrição |
| --- | --- | --- |
| img | HTMLImageElement | O elemento HTML da imagem que contém a textura a ser utilizada em uma ou várias sprites |

# Exemplo
Considere o seguinte código para carregar uma textura simples:
```
var novaTextura = new Texture("imagens/personagem.png");
var novaSprite = new Sprite(novaTextura);
drawSprite(novaSprite, 100, 150);
```
Neste exemplo acima, primeiro o arquivo `personagem.png` é carregado para a variável `novaTextura`. Em seguida, cria-se uma Sprite na variável `novaSprite` usando a textura carregada, e depois exibe a imagem na tela, na posição XY 100,150.

## Boas práticas
Se a imagem da textura será dedicada pra uma única sprite, **não é necessário** criar a textura primeiro para depois criar a Sprite; você pode repassar a string do caminho da imagem direto no argumento de criação da Sprite:
```
var novaSprite = new Sprite("imagens/personagem.png");
```

Consulte a documentação de [Sprites](https://github.com/leo150250/leoEngine/wiki/Sprites) para mais informações sobre como as texturas são utilizadas na engine.