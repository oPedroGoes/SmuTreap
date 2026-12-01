# SmuTreap

> 🚧 **Projeto em desenvolvimento: ainda não funciona corretamente.** Problemas conhecidos estão listados abaixo.

## O que é

Trabalho da disciplina Estruturas de Dados II (UEL), escrito em C. O programa armazena formas geométricas (círculo, retângulo, linha e texto) em uma **treap espacial**, com bounding boxes, prioridade e taxa de promoção. A estrutura é genérica: cada tipo de forma é tratado por descritores e ponteiros para função (cálculo de bounding box, ponto interno, dentro de região).

O programa lê um arquivo `.geo` (que descreve as formas) e, opcionalmente, um arquivo `.qry` (consultas sobre as formas), e gera saídas em SVG, DOT (a árvore, para o Graphviz) e TXT (relatório das consultas).

## Estrutura de pastas

| Pasta | Conteúdo |
|---|---|
| `src/` | Código-fonte em C e `Makefile` |
| `entradas/` | Arquivos `.geo` e, em subpastas com o nome de cada `.geo`, os arquivos `.qry` |
| `saidas/` | Destino dos arquivos gerados (vazia no repositório) |

## Como compilar

```
cd src
make
```

O executável `ted` é gerado em `src/`.

## Como executar

Na raiz do repositório:

```
./src/ted -e ./entradas -f 00-vaso-simples.geo -o ./saidas/ -q clone.qry -p 1000 -hc 10 -pr 1.20
```

| Parâmetro | Significado |
|---|---|
| `-e` | Diretório de entrada, onde ficam os `.geo` |
| `-f` | Nome do arquivo `.geo` (obrigatório) |
| `-o` | Diretório de saída (obrigatório) |
| `-q` | Nome do arquivo `.qry` (opcional). É procurado em `<diretório de entrada>/<nome do .geo sem extensão>/`; passe só o nome do arquivo, sem subpasta |
| `-p` | Prioridade máxima dos nós da treap |
| `-hc` | Hit count da treap (valor maior ou igual a 1), usado no controle de promoção dos nós |
| `-pr` | Taxa de promoção da prioridade (maior que 0; por exemplo, 1.10 aumenta a prioridade em 10%) |

Se `-p`, `-hc` ou `-pr` forem omitidos, o programa usa valores padrão definidos no código. A tolerância (epsilon) é fixa, em `0.0001`.

Arquivos gerados em `saidas/`, para `00-vaso-simples.geo` com `clone.qry`:

- `00-vaso-simples.svg`: formas lidas do `.geo`
- `00-vaso-simples-clone.svg`: formas após as consultas, com anotações
- `00-vaso-simples-clone.dot`: a treap, em formato DOT
- `00-vaso-simples-clone.txt`: relatório das consultas

Cada mapa de teste tem seus `.qry` em `entradas/<nome do .geo>/`. Exemplo na bandeira da Suécia:

```
./src/ted -e ./entradas -f 01-band-suecia.geo -o ./saidas/ -q spy.qry -p 1000 -hc 10 -pr 1.20
```

## Comandos de consulta

Lidos de `comandosQry.c` e `processaQry.c`. As seleções são numeradas de 0 a 99.

| Comando | Formato | O que faz |
|---|---|---|
| `selr` | `selr n x y w h` | Seleciona, na seleção `n`, as formas inteiramente contidas na região retangular |
| `seli` | `seli n x y` | Seleciona a forma que está na coordenada `(x, y)` (com tolerância epsilon) e a guarda na seleção `n` |
| `disp` | `disp id n` | Dispara as formas da seleção `n` na direção da linha `id` e relata os alvos atingidos |
| `transp` | `transp id x y` | Move a forma `id` para a posição `(x, y)` |
| `cln` | `cln n dx dy` | Clona as formas da seleção `n`, deslocando as cópias em `(dx, dy)` |
| `spy` | `spy id` | Relata as formas encontradas na área de espionagem da forma `id` |
| `cmflg` | `cmflg id corBorda corPreenchimento largura` | Altera cores e largura de borda das formas encontradas a partir da forma `id` (mesma busca do `spy`) |
| `blow` | `blow id` | Explode a ogiva `id` na sua posição, removendo e relatando as formas destruídas |

## Problemas conhecidos

Observados rodando todos os `.qry` de `entradas/` (22 arquivos) com e sem AddressSanitizer. A conferência visual das saídas SVG ainda não foi feita.

- **Estouro de buffer em `leitura_qry` (`processaQry.c`):** o buffer `comm` é alocado com 7 bytes, mas lido com `sscanf("%7s")`, que pode escrever até 8 bytes. O AddressSanitizer acusa `heap-buffer-overflow` em todos os 22 `.qry`. No build normal o programa roda sem acusar o erro.
- **`selr` falha em `01-band-suecia`:** `sel-0-r1.qry` e `sel-1-r1-r2.qry` terminam com `(removeNoSmuT_aux) Erro: no nao encontrado.` e código de saída 1.
- **Vazamento de memória:** o LeakSanitizer acusa vazamentos mesmo executando só com o `.geo`, sem `-q`.
- **Warnings de compilação:** 5 avisos `-Wunused-parameter` (3 em `SmuTreap.c`, 2 em `comandosQry.c`).
- **Pendências anotadas no desenvolvimento:** testar `cln` e revisar a promoção dinâmica de prioridade.

## Próximos passos

1. Corrigir a alocação de `comm` em `leitura_qry` (reservar espaço para 7 caracteres mais o terminador).
2. Investigar a falha de `removeNoSmuT_aux` no `selr` e eliminar os vazamentos de memória.
3. Conferir visualmente as saídas SVG e DOT de cada consulta e revisar `cln` e a promoção dinâmica.

## Tecnologias

C, Make, SVG, Graphviz (DOT).
