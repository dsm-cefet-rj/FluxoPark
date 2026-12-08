# AV2 de GPTI

Repositório: https://github.com/DanDezerto/FluxoPark

A nota abaixo soma os três relatórios e o termo de encerramento. A nota é do grupo.

| Aluno | Nota |
| --- | ---: |
| Maria Luisa Santiago Vieira | 96/100 |
| Ana Clara dos Santos Morais | 96/100 |
| Juan Silva Mendes | 96/100 |
| Manuela Ribeiro Rodrigues da Silva | 96/100 |
| Beatriz Daniel Manhães | 96/100 |

| Relatório | Arquivo | Nota |
| --- | --- | ---: |
| Status Report 1 | `docsGerencia/av2/status-report-1-fluxopark.md` | 25/25 |
| Status Report 2 | `docsGerencia/av2/status-report-2-fluxopark.md` | 23/25 |
| Status Report 3 | `docsGerencia/av2/status-report-3-fluxopark.md` | 25/25 |
| Termo de encerramento | `docsGerencia/av2/termo-de-encerramento-fluxopark.md` | 23/25 |

## Status Report 1 — 25/25

**O que ficou bom.** A data de status é 06/10/2026, 23:26, o corte da entrega da PSW. O relatório foi entregue em 12/10. A seção 3.2 percorre os pacotes 1.4.1 a 1.4.7 com o critério copiado do dicionário. Cada resultado diz se foi visto rodando (execução) ou lido no código. A seção 2 recomenda não aceitar os cinco pacotes que falharam ou não foram demonstrados, com o fato de cada um. O registro M-01 a M-09 trata como acréscimo o que foi construído fora da EAP sem pedido. As decisões D1 a D5 vão ao patrocinador com prazo.

**Para melhorar.** Na matriz da seção 4, REQ-08 e REQ-09 aparecem como "Atendido" já no M1. Os dois têm parte no M2: o erro 403 no servidor e o frontend na API própria. No marco 1, o certo é "atendido na parte do M1", com o requisito ainda aberto. O mesmo vale para REQ-06, que aparece como "Atendido, segundo a equipe" mesmo com o pacote 1.4.1 reprovado no próprio relatório. Os registros 5.1 e 5.2 também não têm coluna de dono. Ponham um responsável em cada questão e em cada mudança desde o primeiro relatório.

## Status Report 2 — 23/25

**O que custou pontos.** Custo, 2 pontos. A seção 6.2 diz que "nenhuma semana tem apontamento por atividade" e que todas as semanas, da S1 à S11, foram reconstituídas a partir da carga semanal declarada. Na PSW, isso deu 3,5 h por aluno; na gestão, 5 h por pessoa. Até a AV1, a regra aceita a hora reconstituída como o planejado, desde que o texto diga isso. Depois da AV1 (S9 a S11), o custo real tinha de sair de apontamento por pessoa e por atividade. A reconstituição também deu 3,5 h por semana a Daniel e Walter, que não tinham declarado horas. O SR3 corrige isso em Q-28, e o CR da PSW cai de 154 h para 77 h. Teria ficado certo com o apontamento começando logo depois da AV1 e com a reconstituição limitada ao que foi declarado.

**O que ficou bom.** As tabelas 6.3 e 6.4 trazem, por atividade, esforço, VP, CR, restante, regra 20/80 escrita e VA. As seções 8 e 9 fazem VPr, VC, IDP, IDC, EPT e ENT com a conta e a premissa, e a sensibilidade 0/100 e 50/50 mostra que a conclusão não depende da regra. O caminho crítico (seção 5) leva a uma data prevista do M2, e a seção 12 dá ao patrocinador opções com o efeito em horas.

**Para melhorar.** A tabela 4 deixa o início real como "não registrado" em todas as atividades. A situação de cada atividade sai em texto ("atrasada"), sem semáforo por atividade. Registrem a data real de início e deem a cor com o motivo também na linha da atividade, não só no resumo por área.

## Status Report 3 — 25/25

**O que ficou bom.** A seção 4 atualiza a conta e corrige abertamente o CR do SR2 (Q-28). A seção 8 traz a qualidade vista na verificação. O Anexo A tem solicitações de mudança formais (SC-01 a SC-06), com motivo, impacto em escopo, prazo, custo, qualidade e risco, e a decisão pedida. A seção 5 avalia cada pessoa, inclusive a gerência, com ação, dono e data. O registro de riscos (7.1) diz a situação de cada risco e a fatia da reserva. A seção 7.3 dá o semáforo geral, e a 7.2 lista os riscos novos.

**Para melhorar.** Na tabela 4.4, D07 e D03 recebem 100% de VA porque o professor deu nota cheia na correção da AV1. O próprio texto admite que a tolerância visível, o estado pendente e as avaliações fictícias do mock continuam faltando. Pela regra de vocês, a atividade só vale 100% quando o critério do dicionário é cumprido. Se o patrocinador aceitar sem esse critério, registrem o aceite como mudança do critério.

Na seção 6, as linhas gestão–PSW e da gestão interna se apoiam em atas que, segundo o próprio cabeçalho, "não são atas de reuniões ao vivo" e resumem mensagens de grupo. Isso não prova comunicação. Usem e-mail institucional, reunião com ata ou transcrição e commits, como a correção do plano na própria seção 6 já propõe.

Na seção 5, Walter, com 0 commits, aparece como "Neutro". Sem commit, a pessoa está fora do projeto, e a classificação deve dizer isso.

## Termo de encerramento — 23/25

As duas portas passam. As lições estão na seção 6 (L-01 a L-10). O campo de assinatura do patrocinador está na seção 12, numa tabela com o cabeçalho `| Papel | Nome | Assinatura | Data |` e a linha `| Patrocinador (dá ciência; aceita o M2 com a lista das seções 2.2 a 2.5) | Prof. Diogo Silveira Mendonça | | |`, com assinatura e data em branco.

São 5 pontos do termo de abertura, 4 das seis áreas, 4 do que ficou de fora, 5 de desempenho e arquivo e 5 de lições.

**O que custou pontos.** Seis áreas, 2 pontos, na parte de riscos. A linha "Riscos" da seção 5 diz que "9 das 17 ameaças ocorreram, e nenhuma contingência foi executada por completo". Os gatilhos eram vistos, mas não escalados. O RG01 terminou em redução de escopo, não em resposta. Teria ficado certo com as contingências executadas quando os gatilhos dispararam, cada uma com o efeito registrado.

**O que ficou bom.** A seção 1 confere os seis objetivos do termo de abertura contra o critério fixado, com situação e causa. As seções 2.2 a 2.5 dizem o que passou, o que passou em parte, o que não passou e o que saiu, cada item com a causa. As lições têm fato com data, causa e o que muda. Exemplos: L-02 (apontamento desde a S1), L-06 (decidir no mesmo status quando o gatilho dispara) e L-10 (liberar a fase por pacote aceito).

**Para melhorar.** A seção 4.2 e o plano v3.0 já ajustam a linha de base de custos pela SC-06 (476 h para 352 h; 416 h com a contingência). Mas o registro escrito da aprovação ainda é pedido na pendência P-02. A linha de base só muda depois da aprovação. Até lá, o realizado se compara com a linha de base original e o efeito da SC-06 aparece à parte. O mesmo vale para a M-11 (PostgreSQL no lugar de MongoDB), que chegou sem pedido.

Na seção 11, os links do termo de abertura e do caso de negócio apontam para `docsGerencia/av2/`, mas esses arquivos estão em `docsGerencia/av1/`. O índice `README.md` ainda depende da pendência P-05. Deixem os documentos finais linkados e conferidos no GitHub antes de pedir a ciência.
