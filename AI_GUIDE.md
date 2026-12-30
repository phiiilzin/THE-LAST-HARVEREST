# THE LAST HARVEST — Guia central para agentes

## Objetivo
Jogo de terror rural 3D desenvolvido em Godot 4.8 usando GDScript. O objetivo de plataforma inclui navegador, além de builds nativas quando necessário. A experiência deve priorizar suspense crescente, exploração, atmosfera e continuidade narrativa.

## Antes de editar
1. Leia este arquivo e os documentos do roteiro antes de alterar qualquer coisa.
2. Inspecione o projeto e os assets existentes. Reutilize recursos bons; não recrie por conveniência.
3. Identifique a versão atual, branch e alterações ainda não integradas.
4. Preserve a premissa, o tom e os acontecimentos aprovados do roteiro.
5. Se faltar informação importante, registre a dúvida em vez de inventar fatos permanentes.

## Regras para todas as IAs
- Não apagar, sobrescrever ou renomear trabalho de outro agente sem necessidade documentada.
- Fazer mudanças isoladas e pequenas sempre que possível.
- Mudanças grandes devem ocorrer em branch própria e passar por revisão.
- Não declarar uma função pronta sem testar sua execução real.
- Ao editar o roteiro, manter a continuidade e explicar exatamente o que mudou.
- Não incluir chaves, senhas, tokens ou dados privados no repositório.
- Registrar cada alteração com data e horário em America/Sao_Paulo, agente, arquivos afetados, motivo e resultado dos testes.
- Não substituir o histórico Git. Versões anteriores devem continuar recuperáveis.

## Fluxo recomendado
1. Ler documentação e conferir o estado do projeto.
2. Descrever brevemente a tarefa e os arquivos que pretende alterar.
3. Implementar somente o escopo solicitado.
4. Executar verificações de sintaxe, importação e testes aplicáveis.
5. Pedir revisão independente para mudanças relevantes.
6. Corrigir os problemas encontrados.
7. Registrar a alteração e criar commit claro.
8. Criar uma versão identificada em VERSOES apenas quando houver um marco testado.

## Roteiro e documentação
O roteiro oficial deve ficar em DOCUMENTACAO/ROTEIRO.md. Ele é a referência narrativa principal. HISTORICO/ALTERACOES.md registra cada edição; HISTORICO/DECISOES.md guarda decisões aprovadas; AGENTES/ descreve papéis e instruções específicas.

## Organização pretendida
- DOCUMENTACAO/: roteiro, história, personagens, criaturas e mecânicas.
- VERSOES/: snapshots ou referências de cada versão aprovada, sem sobrescrever versões antigas.
- HISTORICO/: alterações, agentes e decisões.
- PROJETO/jogo/: projeto Godot executável.
- ASSETS/: modelos 3D, texturas, sons e animações.
- AGENTES/: planejamento, desenvolvimento, revisão e testes.
- TESTES/: casos, resultados, bugs e evidências.

## Alvo navegador: regras técnicas
- Continuar em GDScript. Não migrar o jogo para JavaScript.
- Exportar Godot 4 para Web usando o renderer Compatibility, que é o renderer suportado na Web.
- A exportação Web do Godot 4 requer WebAssembly e WebGL 2.0 no navegador.
- Preferir exportação sem threads para reduzir exigências de isolamento/cabeçalhos especiais do servidor, salvo necessidade comprovada.
- Testar Chrome/Chromium e Firefox; validar Safari separadamente.
- Criar perfil de qualidade Web: limitar resolução, sombras dinâmicas, luzes, partículas, pós-processamento, polígonos e tamanho de texturas.
- Verificar controles por toque e teclado, áudio, carregamento, memória e desempenho em celulares e computadores.
- Hospedar os arquivos exportados em servidor HTTPS compatível. Não abrir index.html diretamente como arquivo local.
- Recursos nativos ou extensões que não funcionem na Web devem ter alternativa ou ser removidos da build Web.

## Registro de alteração
Use este formato em HISTORICO/ALTERACOES.md:
| Data | Horário (America/Sao_Paulo) | Agente | Versão/commit | Arquivos | Descrição | Testes e resultado |
|---|---|---|---|---|---|---|

## Importante
Este guia não substitui o roteiro completo nem prova que a build Web já funciona. A compatibilidade só pode ser confirmada depois de exportar e testar o projeto real em navegadores e dispositivos-alvo.
