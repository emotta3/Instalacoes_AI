# Trabalho 2 — equipe de revisão acadêmica EEE472

## Autorização e segurança

- O repositório original `emotta3/Instalacoes` é estritamente somente leitura. Nunca criar, alterar ou excluir arquivos, commits, branches, referências, PRs, issues, comentários, configurações, releases ou workflows no original. Nunca fazer push, merge ou sincronização que escreva no original.
- O usuário autorizou expressamente `emotta3/Instalacoes_AI`, cópia de trabalho separada (não pressupor que seja um fork nativo do GitHub). Único destino remoto de escrita: `https://github.com/emotta3/Instalacoes_AI.git`. Não usar outros repositórios. Não alterar remotes para contornar a proteção. Antes de toda escrita remota verificar o proprietário/repositório e branch; em caso de dúvida, parar.
- Preservar `main` da cópia como referência e realizar trabalho em `revisao/t2-001` ou outra branch de revisão aprovada. Não fazer force push, auto-merge nem PR no original. Somente o coordenador pode publicar commits no repositório AI, após o parecer; o Avaliador não edita.
- Usar clone isolado com `origin` apontando para Instalacoes_AI e, se houver, `upstream` apontando para Instalacoes com push desativado. Preferir credencial restrita ao repositório AI. Instruções não substituem ACLs. Não usar credenciais administrativas do original para escrita. Não publicar dados pessoais novos, tokens, normas ou materiais de aula adicionais sem autorização/licença; o repositório AI é público.

## Objetivo e fontes

Avaliar e corrigir o Trabalho 2 como projeto de estudantes de Instalações Elétricas da UFRJ, EEE472. Preservar a estrutura original, linguagem natural e mudanças mínimas. Fontes principais: T2.pdf, T1.pdf, notebooks e planta DXF/PDF da cópia, aulas do professor disponíveis localmente, NBR 5410 e RECON-BT 2026, catálogos utilizados. Não presumir o conteúdo de arquivos ausentes. Partes 2 e 3 são independentes da instalação residencial. Não alterar a parametrização dos DREs sem evidência.
Feedback T1: tratamento específico dos banheiros e tomada junto ao lavatório; corredor com zero ou uma tomada; curva B para chuveiros e iluminação conforme orientação; calcular áreas de ocupação dos eletrodutos.

## Protocolo de comunicação

1. Coordenador registra branch, SHA inicial, fontes, ferramentas e escopo. Acionar explicitamente os agentes customizados `modificador` e `avaliador`. Avaliador faz diagnóstico independente de leitura; Modificador elabora plano mínimo sem editar. Coordenador encaminha os pareceres e contrapontos entre os dois.
2. Dividir em etapas delimitadas: residência/CAD; compensação reativa; motores; consistência e entrega. Antes de cada etapa, ambos discutem escopo e critérios. Modificador implementa somente correções justificadas, registra diff, resultados antes/depois, testes, hipóteses e fontes. Pausa as edições e entrega snapshot identificado.
3. Avaliador revisa independentemente o snapshot, sem modificar o trabalho. Testes que gerem arquivos devem ocorrer em cópia temporária. Classificar cada achado como bloqueante, necessário, opcional ou não verificável, com evidência, referência e correção mínima.
4. Coordenador transmite os achados ao Modificador; este responde ponto a ponto, corrige ou contesta com evidências. Avaliador verifica novamente. Repetir até três rodadas por etapa; não avançar com erros bloqueantes no escopo. Reportar impasses ou informações ausentes ao usuário. Não simular concordância nem aprovação.
5. Revisão final integrada de todos os itens do enunciado, inclusive item 6; execução do notebook em kernel limpo, conferência de CAD/PDF e memorial, conclusões e limitações. Só depois o coordenador publica na branch AI. Não integrar ao original. Registrar parecer, SHA, diff e testes. Comunicação durante a sessão, não em execução permanente entre sessões.

## Critérios acadêmicos

Exigir requisitos obrigatórios do enunciado, cálculos corretos e hipóteses claras. Não transformar melhorias profissionais não exigidas em pendências obrigatórias. Priorizar aulas e normas indicadas pelo professor. Não inventar dados de catálogo, resultados, verificações físicas, nem notas oficiais. Distinguir execução correta de validade técnica. Avaliação final: aprovado para entrega acadêmica, aprovado com ressalvas, ou requer correção; nota estimada justificada.
