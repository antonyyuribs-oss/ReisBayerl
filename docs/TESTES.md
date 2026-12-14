# Verificação da versão 1.0

- Sintaxe JavaScript: `node --check app.js`.
- Renderização da interface em Chromium, com viewport 1440×1000 e verificação em 390×844.
- Navegação de perfis, troca de semana, criação e marcação de metas, edição de foco e avaliação, conclusão com desbloqueio, prévias, cadastro de área, reordenação de recompensa, cápsula do tempo, geração de JSON, importação e ajuste de duração foram verificados.
- A estrutura do JSON gerado foi inspecionada para conferir a conclusão, meta marcada e avaliação de uma semana. A importação do próprio JSON foi verificada.
- Não foram observados erros JavaScript durante a sequência automatizada.

Limitação da verificação: o ambiente de execução bloqueia navegação direta por URL local e `file://`. Os testes de interface foram feitos com HTML/CSS/JS carregados em memória e imagens incorporadas exclusivamente no ambiente de teste. O `localStorage` foi simulado, e a geração do backup foi inspecionada antes do download. Não foi possível validar a persistência real entre sessões, downloads pelo navegador de produção, nem o deploy em uma conta GitHub. Recomenda-se conferir esses três pontos após a publicação.


## Verificação adicional — V1.1 Desktop

- Sintaxe JavaScript verificada novamente com `node --check app.js`.
- Chromium em ambiente simulado: 1920×1080, 1920×960 (área útil aproximada com barras do navegador), 1366×768 e 390×844. Sem rolagem global ou overflow horizontal nos três tamanhos desktop. Em 1920×1080, no perfil Estevão inicial, ambas as colunas laterais couberam integralmente; conteúdo mais longo pode exigir rolagem interna. Área do avatar de 571 px de altura nesse cenário.
- Imagens carregadas em todos os tamanhos testados. Navegação, criação de meta, conclusão de semana, desbloqueio de equipamento, gravação em armazenamento simulado e independência dos perfis foram conferidos sem erros JavaScript.
- A Fullscreen API, a persistência real entre sessões e a publicação no GitHub não puderam ser validadas neste ambiente. As capturas foram geradas com o layout real em memória, não com o site publicado.
