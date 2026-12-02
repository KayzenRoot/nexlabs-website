# Plano de conclusão do website Nex Labs Technology

Proposta de planejamento vinculada ao [roadmap #42](https://github.com/KayzenRoot/nexlabs-website/issues/42). Revisão de 2 de dezembro de 2026. Este plano organiza o trabalho. A autoridade para executar cada incremento continua no Work Order admitido e em seu Context Lock.

## O que existe hoje

| Linha | Estado observado | Implicação |
| --- | --- | --- |
| `main` em `e14cfbe4660b076db85e7e529befffe17a098cd1` | M01–M06 e M07A aceitos. Home, Technology, Solutions, Research, Company e Contact. Next.js App Router, TypeScript, poster inicial, 3D lazy na Home, páginas secundárias, Contact sem coleta, CSP, 404 e runtime de produção. | Base canônica. O checkpoint ainda condiciona M07B à conclusão da WO-013. |
| [PR #20](https://github.com/KayzenRoot/nexlabs-website/pull/20) em `2f38a5c673178a43d70ebe491aefded4452b775c` | WO-013 aberta, bloqueada. Context Lock v5 conferido por Git com 30 fontes críticas e 55 fingerprints de código, 0 divergências. Browser Smoke, Release Readiness e Socket verdes. CI Quality e SonarCloud falharam. | Única implementação visual ativa. CD-06 admite correção limitada de dependências. CD-05 exige prova das ferramentas, dos direitos e do isolamento. |
| [Site público](https://www.nexlabs.company/) e PRs #22–25 | Seis rotas originais, Projects, Verification, Engineering, sitemap e robots responderam HTTP 200. Caminho inexistente retornou 404. Sitemap lista cinco casos. As PRs estão abertas sobre branches de release. O SHA do alias não foi revalidado no provedor nesta revisão. | Tratar o prelaunch como linha separada e reconciliar funcionalidade, conteúdo e SEO a partir de prova atual. |
| Dependências | [PR #43](https://github.com/KayzenRoot/nexlabs-website/pull/43) falha CI Quality. [PR #44](https://github.com/KayzenRoot/nexlabs-website/pull/44) falha CI Quality, Browser Smoke, Release Readiness e Vercel. #28 e #29 estão fechadas. | Nenhuma atualização em lote é uma correção comprovada. Revalidar os advisories e separar a parte admitida no CD-06 de atualizações posteriores. |

## Diagnóstico visual

A [master de composição](https://github.com/KayzenRoot/nexlabs-website/blob/e14cfbe4660b076db85e7e529befffe17a098cd1/.engineering/evidence/NEXLABS-WO-007-HOME-HERO-LIVING-ORGANISM/approved-home-visual-master.jpg) mede 1600 × 900. Git blob `52932511adfeb8d372717185fe9a18907625cc0c`, SHA-256 `d7a715dbee7c2174ed6e4a0bcdc02cba0b3a644af5d24845cae55d30f60ff647`. A análise comparou a master com cinco capturas arquivadas na árvore da PR #20. Elas documentam o candidato anterior e não representam uma nova captura de browser. Não foi atribuído um novo score.

| Área | O que já funciona | O que falta |
| --- | --- | --- |
| Hero desktop | Texto à esquerda, N dominante à direita, anéis, planeta, painéis, plataforma e escala humana. | A master envolve o N em um laboratório com perspectiva. O candidato tem espaço lateral escuro, teto pouco legível e anéis que se confundem. Enquadrar o conjunto da câmara, estabelecer teto/laterais e primeiro plano, tornar o piso metálico e separar reflexo cromado, luz de contorno e emissão. Conferir o sentido do N contra o vetor aprovado em todas as projeções, pois a face na captura lê diferente da marca no header e da master. |
| Hero mobile | Texto e ações permanecem legíveis, com uma cena estática abaixo. | Há um trecho vazio entre as ações e a câmara. Testar poster com enquadramento vertical dedicado que mostre o N mais cedo, com área segura para a copy e sem impor recorte desktop ao mobile. |
| Capacidades | Cinco objetos distintos em uma faixa organizada. | Aproximar as silhuetas e a leitura de material: malha neural, camadas flutuantes, globo em rede, toro inclinado e cristal lapidado. Aproximar os cartões do ambiente e compactar o ritmo sem reduzir legibilidade. |
| Research e Technology | Terra e pilha já comunicam duas funções distintas. | Hoje as artes parecem painéis separados e, na captura, o stack invade a área visual do CTA. Compartilhar horizonte, luz e trilhos com o Hero. Dar à Terra perspectiva e escala, ao stack presença física e às ações espaço de leitura e foco. |
| Header, footer e internas | Marca existente, navegação funcional, estado ativo e linguagem azul/escura. A captura de Technology tem ilustração coerente. | Refinar cadência, alinhamento e equilíbrio entre arte e conteúdo. Em rotas novas, usar profundidade com CSS/SVG e imagens próprias. Reter o aviso de prelaunch enquanto aplicável e usar apenas destinos reais. |
| Composição editorial | Fluxo de capacidades, pesquisa e arquitetura está presente. | Fazer os blocos parecerem partes do mesmo ambiente. Usar a densidade da master como referência em desktop sem exigir que todo o conteúdo caiba em 900 px, sobretudo em zoom ou celular. |

Produtos, busca, vídeo, números e redes exibidos na imagem são elementos conceituais. O plano só incorpora funcionalidades ou afirmações amparadas por evidência e escopo admitido. Inglês é o padrão da V1. Português e espanhol seguem em [#41](https://github.com/KayzenRoot/nexlabs-website/issues/41).

## Ordem de execução e PRs

| Ordem | Acompanhamento | Entrega e dependência |
| --- | --- | --- |
| 1. Baseline de segurança e inventário | #38 e #30 | CD-06 na PR #20. Confirmar CI audit e Sonar no candidato atualizado. Em paralelo, inventariar main, #20, #22–25 e o alias público em modo leitura. Registrar matriz por rota, layout, navegação, SEO, contato, dados, fonte e rollback. |
| 2. Restauração visual | #45, PR #20 | Provar direitos e ferramentas antes de produzir assets. Gerar master nova por componente, selecionar e fixar hash. Derivar os frames no Blender Lab MCP oficial isolado, validar o quadro neutro contra a master escolhida e otimizar posters e derivados. Entregar via o runtime atual. Começar pelo Hero, avançar para capacidades e lower Home e depois ajustar navegação e internas. Revisão independente e aceite visual do owner no candidato final. |
| 3. Convergência do prelaunch | #31, dependente de #30 e da aceitação/merge/promoção de WO-013 | Abrir PR de integração após admitir seu Work Order. Reaplicar seletivamente os deltas #22–25 sobre main atualizada. Provar paridade de Projects/details, Verification, Engineering, navegação, contato e SEO. Retestar proteção de Preview e preservar a exceção de produção somente se revalidada. |
| 4. Conteúdo e acabamento editorial | #32, #33, #34, #35 e #36 | Consolidar inventário e decisões de copy/contato por evidência. Abrir PR de conteúdo/experiência sobre a base reconciliada e separar SEO quando a alteração tiver ciclo ou risco próprio. Validar jornadas de capacidades, pesquisa, projetos e contato e completar arte das novas rotas sem um segundo runtime WebGL. |
| 5. Prontidão do candidato integrado | #37, #38, #40 | Atualizações fora do CD-06 só com escopo próprio. Fechar conformidade WCAG 2.2 AA, teclado, zoom, layouts, desempenho, CSP, privacidade, rotas e rollback. PR de prontidão somente se houver mudança concreta no produto, testes ou runbook. Registrar operação, responsáveis, monitoramento mínimo e procedimento de reversão. |
| 6. M07B | #39 | Abrir PR de lançamento apenas com admissão e autorização de produção separadas. Fixar o candidato/digest, validar domínio, política de indexação, compatibilidade com conteúdo publicado, smoke e rollback. |
| Pós-V1 | #41 | Planejar PT/ES, editorial e integrações em incrementos separados. |

Uma PR documental propõe este plano. As demais PRs são abertas quando houver diffs revisáveis e seus predecessores cumpridos. O CD-05 e o CD-06 continuam na PR #20.

## Prova para encerrar

- Três rodadas de crítica da Home com o mesmo enquadramento determinístico, da câmara às seções inferiores. Comparar Hero, header, capacidades e Research/Technology. Registrar os três maiores desvios por rodada, o ajuste e a nova captura. Capturar 1600/1440 desktop, tablet, 390/320 mobile, modo FULL/BALANCED/STATIC, reduced motion e perda de WebGL. Checar também todas as rotas internas integradas.
- Preservar a geometria Precision Blades. Cada asset fica com origem, direitos, dimensões, SHA-256 e vínculo entre imagem selecionada, frames e fallback. A master aprovada fica só como referência. Manter copy em HTML e uma única ilha WebGL lazy na Home.
- Fidelidade independente >=85/100, Hero e N/câmara/material >=15/20 cada, pisos do harness e aceite visual do owner. Os 77/100 históricos são proposta do executor. O log de CI do HEAD observado registra 1 critical, 2 high e 2 moderate. Abrir os resultados atuais do Sonar para confirmar a causa antes de corrigi-la.
- Lint, typecheck, unit, build, auditoria de dependências, E2E, contratos de rotas/SEO/Contact, segurança, acessibilidade e evidência visual. Três suítes de produção consecutivas, no mesmo candidato e com retries 0. Em todas, LCP mobile <=2500 ms, CLS <=0,10, interação <=200 ms, JS inicial <=220 KiB gzip e 3D lazy <=700 KiB gzip. Vincular evidência a SHA e digest. Registrar os checks e avaliações externas contra o HEAD final.
- Registrar revisão independente, critérios do owner, rollback e evidência da linha pública antes de autorização final. Checkpoint Delta permanece proposto até a etapa de promoção prevista pelo processo.

## Limites desta revisão

A conferência HTTP foi somente leitura. Cabeçalhos, auditoria WCAG, desempenho de campo, estado do alias no provedor e regressões do candidato integrado continuam para as etapas acima. Nenhuma suíte local do produto foi executada nesta proposta documental. O serviço Nex Labs não estava entre os containers em execução durante o inventário. O commit local `76607189a68022e2e3028664edca08b4f95f500a` ainda existe em checkout separado e foi preservado. O roteiro usa o baseline remoto admitido em D-0034.

## Referências

- [Work Order WO-013 no HEAD observado](https://github.com/KayzenRoot/nexlabs-website/blob/2f38a5c673178a43d70ebe491aefded4452b775c/.engineering/work-orders/NEXLABS-WO-013-VISUAL-FIDELITY-MASTER-ALIGNMENT.md)
- [Visual Fidelity Report e evidências históricas](https://github.com/KayzenRoot/nexlabs-website/blob/2f38a5c673178a43d70ebe491aefded4452b775c/.engineering/evidence/NEXLABS-WO-013-VISUAL-FIDELITY-MASTER-ALIGNMENT/VISUAL-FIDELITY-REPORT.md)
- [Falha do CI Quality](https://github.com/KayzenRoot/nexlabs-website/actions/runs/41106170279/job/124236455094)
