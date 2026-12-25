# SPEC: daily-japanese-coach (v0.2)

## Objetivo
Levar um iniciante a se virar em situações práticas em japonês, em 30 ou 60 minutos por dia, usando apenas um chat de IA num editor, com progresso mensurável.

## Público
Qualquer pessoa que clonar o repositório, falante de português (Brasil) ou inglês, a partir do zero.

## Fora do escopo do MVP
Preparação para o JLPT, frontend, áudio gerado, reconhecimento de voz, outros idiomas de instrução, trilhas além de geral e viagem.

## Perfil (setup)
| Campo | Opções |
|---|---|
| Idioma das respostas | pt-BR, en |
| Competências (1 a 4) | listening, reading, writing, speaking |
| Tempo por sessão | 30 ou 60 minutos (máximo 60 por dia) |
| Dias por semana | 1 a 7 |
| Trilha | geral, viagem |
| Nível inicial | zero, sabe kana, já estudou um pouco |

## Skills
| Skill | Faz | Lê | Grava |
|---|---|---|---|
| `jp-setup` | cria ou altera o perfil | perfil | `profile.md` |
| `jp-plan` | ordem das missões e próximas sessões | perfil, missões, relatório | `plan.md` |
| `jp-session` | conduz a sessão e avalia missões | perfil, plano, cartões, missões | `log.md`, `cards.md`, `missions.md`, `plan.md` |
| `jp-cards` | revisão espaçada e exportação Anki | `cards.md` | `cards.md` |
| `jp-report` | métricas e ajustes | tudo em `study-data/` | `report.md` |

O prefixo `jp-` evita conflito com os outros coaches instalados na mesma máquina.

## Regras do plano
- **Rodízio:** cada sessão tem um foco principal, alternando entre as competências escolhidas.
- **Sem atraso acumulado:** o plano avança por sessão feita, não por data.
- **Missões:** 5 por trilha, em ordem sugerida que o aluno pode trocar. Ver `content/missions.md`.
- **Kana:** em paralelo com as missões. O romaji aparece até o aluno acertar 90% da leitura de hiragana e katakana em dois dias diferentes.

## Avaliação de missão
- Cada missão tem uma lista "consigo fazer", separada por competência.
- Só contam as competências escolhidas pelo aluno.
- Passa quem, sem consulta, acerta pelo menos 1 dos 2 itens de cada competência escolhida e 75% do total. O aluno pode tentar de novo em outra sessão.
- A missão aprovada continua aprovada se o aluno mudar as competências. Fica registrado com quais passou, e o coach oferece reforço nas novas, sem reabrir a missão.
- Speaking é autoavaliado. Listening usa áudio externo.

As metas de 75% e 90% são escolhas deste projeto.

## Método
- Revisão espaçada em caixas de Leitner: 1, 3, 7, 14 e 30 dias.
- Recordação ativa: o aluno responde antes de ver a resposta.
- Exemplos simples: uma ideia por vez, com no máximo três exemplos.
- Shadowing para speaking e listening, com áudio externo.

As fontes consultadas até aqui são blogs comerciais; não há estudo revisado por pares levantado para estas escolhas.

## Vídeos
- Até 10 minutos; em português quando houver, senão em inglês ou japonês simples.
- Ao menos um vídeo conferido por missão.
- Sem link conferido, o chat sugere termos de busca. Nunca inventa links.

## Métricas
Minutos estudados, dias estudados por semana sobre os dias planejados (duas sessões no mesmo dia contam um dia), acerto nos cartões, missões aprovadas.

## Instalação
1. Clonar o repositório; o `AGENTS.md` direciona o chat para as skills.
2. Como plugin, pelo manifesto `.claude-plugin/plugin.json`.

Os dados do aluno ficam em `study-data/` na pasta aberta. O suporte a plugin varia entre assistentes e não faz parte do teste do MVP.

## Requisitos
- Só Markdown e o manifesto JSON: nenhum script, servidor ou chave de API.
- Funcionar por `AGENTS.md` quando o assistente não carregar skills.
- Arquivos de estado pequenos, para poupar cota do plano gratuito.

## Critérios de aceite
Ambiente de teste: VS Code com GitHub Copilot Free.

1. Num clone novo, o setup cria o perfil em uma conversa.
2. A sessão respeita o tempo do perfil, usa o foco do rodízio e registra o resultado.
3. Um cartão errado volta no dia seguinte.
4. O relatório traz as quatro métricas, calculadas só do que está gravado.
5. Funciona em pt-BR e en.
6. Uso por uma semana, com pelo menos uma missão aprovada.

## Em aberto
- O Copilot Free carrega Agent Skills? Testar; o `AGENTS.md` é a alternativa.
- Assistir aos vídeos das 10 missões para avaliar o conteúdo e confirmar o idioma.
- Buscar vídeos em português para as missões que só têm em inglês ou japonês.
- Testar a instalação como plugin.
