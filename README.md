# Reis Bayerl — V1.2 Desktop Matrix

Versão desktop otimizada para 1920x1080, com visual de central de comando em estilo espião/Matrix e avatares 3D em PNG.

## Correções desta versão
- Avatares padrão usam arquivos PNG em `assets/`, com querystring de revisão para evitar cache antigo.
- Fundo e painéis restaurados para a estética spy/Matrix solicitada.
- Estrutura continua ocupando a tela toda do notebook/monitor.

## Publicação
Publique todo o conteúdo da pasta na raiz do repositório GitHub Pages.

Aplicação web estática para um ciclo familiar de transformação, com planejamento adaptativo, cinco perfis, identidade visual de ninjas e evolução por conquistas semanais. Versão 1.2 — Desktop.

## Publicar no GitHub Pages

1. Extraia o ZIP recebido para uma pasta no computador.
2. No GitHub, crie um repositório (por exemplo, `reis-bayerl`).
3. Abra o repositório, use **Add file → Upload files** e envie o conteúdo extraído, incluindo as pastas `assets` e `docs`. O arquivo `index.html` deve ficar na raiz do repositório, não em uma subpasta. Confirme o commit.
4. Abra **Settings → Pages**. Em **Build and deployment**, escolha **Deploy from a branch**, selecione a branch `main` e a pasta `/ (root)`. Clique em **Save**.
5. Use a URL informada pelo próprio GitHub na área Pages (geralmente `https://SEU-USUARIO.github.io/reis-bayerl/`).

Não é necessário instalar Node.js, configurar banco de dados, contratar hospedagem ou executar um build. Todos os recursos gráficos estão incluídos. As imagens e os scripts utilizam caminhos relativos, inclusive quando o projeto está em uma subpasta do domínio.

> **Privacidade:** em geral, uma página do GitHub Pages pode ser pública mesmo que os dados sejam locais. A disponibilidade de repositórios privados e controles de acesso varia conforme o plano. Esta versão contém os nomes e as imagens aprovadas dos integrantes, além dos focos iniciais. Confira o conteúdo antes de publicar. Nunca envie os arquivos pessoais de backup ao repositório. A aplicação não possui autenticação nem sincronização em nuvem.

## Layout para notebook e monitor

O painel foi ajustado para ocupar toda a área útil do navegador, especialmente em 1920 × 1080. Use **Tela cheia** na barra superior (ou F11 no Windows) para ocultar as barras do navegador. A tecla Esc ou o botão de tela cheia permite sair do modo nativo; se utilizar F11, pressione F11 novamente. A navegação fica à esquerda, o personagem e o arsenal no centro, e o planejamento à direita. No desktop, a página não tem rolagem global: as colunas laterais e o arsenal podem rolar internamente quando necessário. Em telas menores, a estrutura se adapta e permite rolagem normal. A escala de exibição do Windows e o zoom do navegador alteram a área útil; use zoom 100% como ponto de partida.

## Abrir no computador

É possível testar abrindo `index.html` com as pastas ao lado. Para um armazenamento local com origem estável, prefira servir a pasta por HTTP ou utilizar o GitHub Pages. Caso tenha Python instalado, abra um terminal dentro da pasta e execute `python -m http.server 8000`, depois abra `http://localhost:8000` no navegador.

## Estrutura

```
index.html          Página principal
styles.css          Frontend responsivo e animações
app.js              Dados, renderização, edição e persistência
assets/
  familia.webp      Arte original aprovada, otimizada para web
  antony.webp       Avatar recortado
  debora.webp       Avatar recortado
  estevao.webp      Avatar recortado
  alvaro.webp       Avatar recortado
  crest.svg         Brasão do projeto
docs/
  PROJETO.md        Fundamentação e decisões estratégicas
  MANUAL.md         Guia de uso
  DADOS.md          Estrutura do backup e privacidade
  TECNICO.md        Arquitetura e limitações
  TESTES.md         Verificações executadas
CHANGELOG.md        Registro da versão
.nojekyll           Publicação estática sem Jekyll
.gitignore          Evita envio acidental de backups nomeados pelo app
```

## Funcionalidades

- Família e quatro integrantes, com 8 áreas coletivas e 19 individuais iniciais.
- Ciclo inicial de 12 semanas, fases ajustáveis, metas criadas semanalmente, avaliação e conclusão manual independente por perfil.
- Avatares com a arte aprovada, animação suave e efeito de profundidade; equipamentos cumulativos, prévias sem alterar o progresso e primeira recompensa com duas katanas nas costas.
- Personalização de nomes, cores da interface, imagens, áreas, objetivos, reuniões, fases, duração, critério de conclusão, sequência e nomes das recompensas.
- Cápsula do tempo inicial e final.
- Salvamento local, backup completo JSON e resumo em Markdown para o ChatGPT.

## Observações importantes

A arte aprovada é uma renderização 3D estática, não um arquivo 3D com malha. Para preservá-la com qualidade, o aplicativo usa imagens recortadas e camadas vetoriais de equipamentos com animação e parallax. Não há rotação 360° real nem modelagem esquelética nesta entrega. A cor do perfil altera a interface e os detalhes das recompensas; a imagem do uniforme não é recolorida automaticamente. Para mudar fisicamente o rosto, cabelo, uniforme ou cor dos olhos, substitua a imagem na opção **Personalizar**. A prévia de família utiliza a imagem coletiva aprovada; as conquistas aparecem nos perfis individuais e no resumo familiar.

Os dados do Rastro não foram migrados. O arquivo original foi utilizado como referência técnica para armazenamento e exportação, e permanece intacto. O formato de backup do Reis Bayerl é próprio.