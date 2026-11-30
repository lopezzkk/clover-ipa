# Perfil de desempenho — versão Babylon (ramo `babylon-completo`)

Gerado em 21/11/2026, seguindo o método da skill `perf-profile` (Claude Code Game Studios):
medir antes de otimizar, separar o que foi medido do que não foi, e nunca dar "passou" sem dado.

## Como foi medido

- Navegador sem placa de vídeo (Chromium com renderização por software), Vila Hage e Capital, gráfico **alto**.
- Tempo de processador por parte da ponte, com `PONTE141.info().perfil` (média móvel em ms por quadro).
- Desenhos por quadro com o contador do Babylon (`desenhos`), ligando e desligando sombra e brilho para separar cada passada.

## Metas

| Métrica | Meta | Medido | Situação |
|---|---|---|---|
| Quadros por segundo no celular | nenhuma meta definida | não dá para medir sem aparelho real | NÃO AVALIADO |
| Desenhos por quadro (alto, vila) | nenhuma meta definida | **723 → 354** | melhorou 51% |
| Memória JS | nenhuma meta definida | ~174 MB | NÃO AVALIADO (sem meta) |
| Tempo da cópia da cena (three → Babylon) | nenhuma meta definida | ~8,5–9 ms por quadro | ponto mais caro do processador |

O tempo de desenho (`desenhoBabylon`, ~90–120 ms) vem da renderização por software do teste e **não** representa um celular com placa de vídeo.

## Pontos quentes encontrados

| # | Onde | Problema | Correção | Situação |
|---|---|---|---|---|
| 1 | Camada de brilho | A regra "só desenha o que brilha" não estava valendo no Babylon 8 (a regra fica numa camada interna) — ~250 desenhos a mais por quadro | Regra aplicada também na camada interna | **Corrigido** |
| 2 | Sombras | 224 objetos faziam sombra, inclusive longe do jogador, onde a sombra nem aparece | Só fazem sombra os objetos a até 60 m do jogador (revisado a cada meio segundo) | **Corrigido** (224 → 74) |
| 3 | Cópia da cena (three.js → Babylon) | ~9 ms por quadro percorrendo a cena do three.js | Só some quando cada parte do jogo for refeita direto em Babylon | Pendente (fase de tirar o three.js) |
| 4 | Montagem do mapa novo | ~0,9 s uma vez ao entrar no jogo | Aceitável por enquanto; pode ir para um trabalhador em segundo plano | A investigar |

Sem mudança visual: as fotos de antes e depois são iguais.

## O que precisa de teste em aparelho real

- Quadros por segundo nos 5 níveis gráficos (celular Android e iPhone).
- Memória depois de 30 minutos jogando.

## Rodada 2 — cópia da cena (21/11/2026)

Medido com amostras sem média (`PONTE141.bruto = {}`), 35–40 quadros por rodada, Vila Hage, gráfico alto:

- A cópia percorre **~5.800 nós** da cena do three.js e traduz **~580 malhas** por quadro; a tradução das malhas é ~2/3 do tempo.
- **Teste 1: "cenário parado"** (conferir cada pedaço do mapa só a cada 8 quadros): 4,5 ms contra 4,8 ms sem ele — ganho de ~6%, dentro do ruído, com risco de atraso visual. **Desfeito.**
- **Teste 2: tradução de materiais sem montar texto a cada objeto** e geometria sem criar objeto novo a cada chamada: em rodadas alternadas, 6,9 / 8,9 ms (antes) contra 7,3 / 7,8 ms (depois). **Sem diferença que dê para provar aqui** (o ruído desta máquina é de ±25%). Mantido porque gera menos lixo na memória, mas sem ganho medido.
- Conclusão: neste computador de testes a cópia da cena custa ~7 ms por quadro e não cai com ajustes pequenos. O ganho grande só vem de **não precisar copiar**: as partes do jogo refeitas direto em Babylon (já feito: terreno, florestas, água, grama, céu, chuva, interface, vilas, castelos, interiores).
- Medir em aparelho real continua pendente.

## Rodada 3 — tirando trabalho do three.js (21/11/2026)

- **Cenário fixo só no Babylon:** 1.565 peças juntadas do mapa (563 pedaços) saem da cena do three.js. Partes percorridas por quadro: 5.792 → 4.230; objetos traduzidos: 579 → 456.
- **Congelamento geral:** peças sólidas paradas por ~2 s viram só Babylon (com correção automática de posição, visibilidade, material e remoção). Personagens ficam de fora. Corrigido depois: peças na camada escondida do jogo (originais já juntadas) e materiais invisíveis não entram.
- **Formas das magias compartilhadas:** formas iguais (mesmo tipo e medidas) usam uma forma pronta no Babylon. Teste com 24 magias: 177 de 200 formas reaproveitadas, 23 novas.
- **Ondas de choque (kShock) nativas:** 0 objetos criados em 33 ondas (antes 66).
- **Materiais das magias:** reserva para reaproveitar quando o jogo libera o material (no teste o jogo não liberou nenhum, então sem efeito medido).

## Rodada 4 — carregamento dos modelos 3D (21/11/2026)

- **Antes:** os 7 modelos .glb (Nero, Grimório do Asta, Espada Destruidora, Slotos, Plumede, Walgner, Belzebu) eram lidos pelo GLTFLoader do three.js (`vendor/089-gl100.js`).
- **Testado e descartado:** o carregador oficial de glTF do Babylon. Ele soma ~970 KB à ponte (materiais PBR e shaders que o jogo não usa). Ficaria mais pesado, não mais leve.
- **Feito:** leitor próprio de .glb na ponte (`modelos.ts`, ~5 KB): lê o arquivo, monta a mesma estrutura que o jogo esperava, e as texturas são carregadas pelo Babylon e usadas direto no desenho (sem converter de novo). O `vendor/089` não entra mais no build Babylon (só no Babylon; a versão publicada não muda).
- **Conferência dado a dado** contra o leitor antigo, nos 7 modelos: nomes, matrizes, posições, normais, UV, cores dos vértices, índices, tipo e cor do material, transparência, lado e tamanho/repetição das texturas — **0 diferenças** (no Nero só a ordem de irmãos na árvore muda, porque o leitor antigo ordenava por quem terminava de carregar primeiro; comparando por nome, 0 diferenças). Caixas de tamanho idênticas.
- **Tempo para ler os 7 modelos** (computador de testes): ~2.930 ms (three.js) → ~140 ms (novo).
- **Tamanho:** −42 KB do leitor antigo, +~5 KB do novo.

## Camada própria — fase 1: matemática (21/11/2026)

- `babylon/src/compat/matematica.ts`: Vector2/3/4, Quaternion, Euler, Matrix3, Matrix4, Color, Box3, Sphere, Plane, Ray e MathUtils com os mesmos nomes e comportamento do three.js r128.
- Teste `babylon/testes/matematica.mjs`: 174 métodos × 1.000 contas aleatórias cada = **185.000 contas iguais ao three.js, 0 diferenças**. Teste de sabotagem (erros colocados de propósito) confirma que o teste pega erros.
- Ainda não ligada no jogo: entra junto com a fase 2 (objetos 3D próprios em cima do Babylon), porque as posições/giros dos objetos usam essa matemática.

## Camada própria — fase 2: sem a biblioteca three.js (26/11/2026)

- O build Babylon **não baixa mais o three.js r128** (603 KB, vindo do cdnjs/jsdelivr/unpkg). No lugar entra a camada própria (`montar-compat.mjs`): só as partes de dados (objetos, formas, materiais, luzes, câmera, texturas, curvas) — **200 KB**, dentro do arquivo do jogo — com a **matemática própria ligada** (as 12 classes de matemática do three.js não entram mais).
- Ficaram de fora: renderizador WebGL, carregadores, áudio, ajudantes. O desenho é só do Babylon. O desenho de reserva (three.js) deixou de existir: se a ponte der erro, o Babylon continua desenhando e o erro fica registrado.
- Teste `testes/camada.mjs` contra o three.js original: todas as 13 geometrias com medidas aleatórias (40 cada), torno, tubo, forma, extrusão, operações de forma, árvore de objetos (giros, mira, posição no mundo, `attach`, clone), câmera e projeção, clique (Raycaster), caixa de tamanho, valores padrão de 24 classes e as constantes — **562 conferências iguais, 0 diferenças**. Teste de sabotagem confirma que ele pega erros.
- Medido no computador de testes (2 rodadas, sem contar o download, que no teste vem do disco): página pronta 2,02–2,12 s → 1,85–1,96 s; memória JS 215–229 MB → 209–215 MB. Diferença pequena, perto do ruído; o ganho real é não baixar 603 KB de fora e não depender desses servidores.

## Rodada 5 — menos objetos copiados por quadro (26/11/2026)

- Medido quem é copiado a cada quadro (Vila Hage, alto): ~425 objetos, quase todos se mexendo. Os maiores grupos: roupas extras de moradores a 120–160 m (o corpo novo já some depois de ~132 m, mas as roupas continuavam soltas no ar e sendo copiadas) e enfeites pequenos que se mexem a 80–180 m (bandeiras, folhas, placas).
- **Correção 1:** morador longe some por inteiro (corpo + roupas extras) — também corrige as roupas "flutuando".
- **Correção 2:** alcance por tamanho: peças com raio < 1 m somem a 55% do alcance do nível, < 3 m a 80%, as grandes vão até o alcance (vale também para as peças congeladas).
- Resultado: **~425 → ~268 objetos por quadro (−37%)**. O tempo em ms ficou dentro do ruído desta máquina (renderização por software, ~1 quadro/s). Desenhos por quadro iguais (~362). Fotos perto e longe iguais.
- Desenhos no passo principal (~227): 92 de malhas copiadas, 40 de cenário juntado, 23 do terreno, 31 de florestas, 158 instâncias em lote (personagens etc.).

## Rodada 6 — o que sobrou da fase 3 (28/11/2026)

- **Os ~30 desenhos a mais no médio/alto:** medido com e sem o congelamento das peças paradas: 324 contra 329 desenhos. Não existem mais (foram resolvidos pelas rodadas 4 e 5).
- **Testado e desfeito:** recalcular só as matrizes que mudaram. Conferido igual ao three.js em 25 árvores aleatórias, mas ficou **mais lento** (0,49 → 0,80 ms com tudo parado, 1,55 → 1,87 ms com metade mexendo, 3.600 objetos): comparar os números custa mais que refazer a conta. O teste das árvores aleatórias ficou no `testes/camada.mjs`.
- **Feito:** a cópia dos objetos que se mexem reaproveita a mesma matriz do Babylon em vez de criar uma nova por objeto a cada quadro (~270 matrizes novas por quadro a menos = menos lixo na memória). Tempo em ms dentro do ruído desta máquina.
- **Conclusão medida:** o que sobra por quadro (matrizes ~2 ms, cópia ~3 ms neste computador de testes) é o trabalho de mover os ~270 objetos que realmente se mexem. Reescrever os 130 arquivos para criar tudo direto no Babylon trocaria essa cópia por outra parecida; o ganho que dá para medir aqui não justifica o risco.

## Rodada 7 — habilidades travando (28/11/2026)

- **Erro grave achado e corrigido:** desde a fase 2, quando aparecia um corpo com ossos (demônios), a ponte dava erro a cada quadro (faltavam contas do Vector4 na matemática própria) e deixava de desenhar o resto da cena naquele quadro. A auditoria não via porque só olhava os erros do jogo. Agora a matemática tem todas as contas do r128 que as partes de dados usam (conferido: 98.500 contas iguais) e **a auditoria também confere os erros da ponte**.
- **Medido em todas as habilidades dos 18 grimórios** (pior quadro de cópia logo depois de soltar a magia):
  - Causa principal: cada mudança de material fazia o Babylon percorrer as ~2.800 malhas da cena procurando quem usa aquele material; as magias criam e mudam centenas de materiais → quadros de 0,5 a 2,6 s.
  - Correções: (1) materiais sem imagem e iguais viram um só no Babylon (a transparência de cada objeto vai na malha); (2) mudanças de material feitas com o aviso desligado e um aviso só no fim — e nenhum quando só a transparência muda; (3) materiais novos não avisam ninguém (ainda não estão em malha nenhuma); (4) transparência da imagem decidida na criação (ligar depois reconferia todos os materiais da cena).
  - Pior quadro por grimório, antes → depois (ms, computador de testes): Sonhos 2.596 → 38 · Espacial 982 → 40 · Fogo 614 → 21 · Sangue 417 → 31 · Sombra 409 → 21 · Raio 238 → 10 · Vento 208 → 49 · Sem grimório 197 → 9 · Leão 106 → 17 · Kotodama 90 → 10 · Água 80 → 10 · Algodão 67 → 11.

## Rodada 8 — gráfico Ultra (29/11/2026)

- Ultra sem SSAO (desenhava a cena inteira mais uma vez num buffer de geometria + 12 amostras por pixel; também deixava auréolas). Imagem mais limpa.
- Sombra do sol no Ultra: 4096 → 2048 (filtro alto mantido). Área da sombra de 96 m: ~4,7 cm por ponto, sem diferença visível; 4× menos memória.
- Quem faz sombra: só dentro da área de sombra (+8 m), e peças com raio < 0,3 m só a até 20 m do jogador. Sombras na vila: 84 → 73.
- Telas com 2× pixels (alto e ultra no celular): camada de brilho em 25% da tela (antes 40%), bloom em 35% (antes 50%) com núcleo 32 (antes 40), sem a passada de nitidez (a imagem já é nítida). Mesmo tamanho na imagem, bem menos pixels processados.
- Teste com tela de celular (2× pixels), Ultra: na versão anterior, soltar a magia de fogo travou o jogo (apareceu "O jogo parou de responder"); na nova, rodou normal. Desenhos por quadro 340 → 329. Fotos antes/depois iguais.

## Rodada 9 — vídeo do iPhone (30/11/2026)

- Vídeo do dono (iPhone, versão publicada): contando quadros diferentes no vídeo, o jogo rodava a ~6–16 quadros/s, com paradas de até 1 s.
- Medido com tela de celular (844×390, densidade 3) e desenho por software: o custo é quase todo **pintar os pontos da tela** — 2× pixels ≈ 1.060 ms por quadro, 1,5× ≈ 710, 1× ≈ 385; sombras ~20%; brilho, bloom e FXAA ~5–10% cada.
- **Celular (tela de toque):** 3D desenhado até 1,5× pixels; filtro da borda da sombra simples; mapa de sombra refeito a cada 2 quadros; efeitos de tela sem HDR. Resultado no teste: médio 476 → 411 ms, alto 916 → 568 ms, ultra 1.218 → 691 ms por quadro (−14%, −38%, −43%). Computador não muda.
- **Correções visuais (comparando com a versão antiga, magia por magia):** brilho dos efeitos agora respeita a transparência de cada objeto (os pilares da Dimensão Espacial pareciam blocos sólidos); material opaco com imagem não recorta mais as partes transparentes e peças opacas de efeito tapam o brilho atrás (o miolo escuro da Fenda Espacial voltou); nuvens escurecem junto quando uma magia escurece o céu.
