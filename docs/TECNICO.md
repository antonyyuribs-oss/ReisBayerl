# Arquitetura técnica

## Implementação

Frontend estático sem dependências externas: HTML, CSS, JavaScript e imagens WebP. Não requer empacotador nem bibliotecas CDN. O `index.html` contém a estrutura do painel, `styles.css` define os componentes e o layout responsivo, `app.js` concentra o estado, a normalização dos dados, a renderização, os eventos e os fluxos de backup.

A aplicação usa uma chave própria de `localStorage` e detecta falhas de gravação, exibindo um aviso quando não puder persistir. Campos dinâmicos são escapados para evitar interpretação como HTML. Importações aceitam somente os tipos visuais previstos; imagens personalizadas são processadas localmente pelo navegador.

## Layout desktop V1.1

A partir de 1051 px de largura e 650 px de altura CSS, a página ocupa 100dvh e toda a largura, com cabeçalho e rodapé fixados pelo fluxo flexível, cronograma horizontal e três colunas. As colunas laterais têm rolagem independente; o painel central usa a altura restante para a arte. O arsenal usa uma faixa horizontal rolável quando necessário. Abaixo desses limites, aplica-se o layout responsivo com rolagem da página. O botão de tela cheia utiliza a Fullscreen API e informa a alternativa F11 se indisponível. O esquema de backup permanece V1 e compatível com a versão anterior.

## Arte e equipamentos

A imagem coletiva aprovada pelo usuário foi otimizada em WebP. Os quatro avatares foram recortados e refinados a partir dessa imagem para conservar a aparência aprovada. O avatar individual é composto por uma camada de equipamentos traseira, a imagem do personagem e uma camada frontal de equipamentos. As recompensas são desenhadas em SVG, com ancoragem aproximada por perfil, gradientes metálicos, cores de identificação e animação de desbloqueio.

O efeito de movimento utiliza animação CSS e parallax em perspectiva. Trata-se de uma apresentação 2.5D de arte renderizada em 3D, não de um modelo tridimensional manipulável. A arte coletiva é estática. A personalização de cores modifica a interface e detalhes dos equipamentos; o uniforme, olhos e cabelo da imagem precisam de uma nova arte para sofrer mudanças visuais. As sobreposições de armadura são ilustrações, não renders com material e iluminação idênticos aos do personagem; seu alinhamento é aproximado, especialmente com imagens personalizadas.

Se futuramente for necessária rotação 360°, será preciso produzir ou obter quatro malhas 3D rigadas, com texturas, equipamentos independentes, poses e animações. Uma opção de arquitetura é glTF/GLB com um renderizador WebGL, mantendo o estado, o planejamento e os backups atuais. Nenhum arquivo GLB está incluído nesta versão.

## Decisões provisórias

A divisão inicial das fases em 4 + 4 + 4 semanas é editável. O critério de realização é manual até que a família o defina. A lista inicial de 12 recompensas é uma sequência demonstrativa e pode ser reordenada. A data de início é deixada em branco. As descrições de objetivos macro são sínteses editáveis, não novos compromissos obrigatórios.

## Limites

- Cinco perfis fixos no esquema V1, com nome, imagem e características editáveis. Não é possível criar ou remover integrantes sem uma alteração de esquema.
- Ciclo editável de 3–24 semanas, com até 24 recompensas por perfil. Tipos visuais disponíveis: 12.
- Sem autenticação, conta, sincronização, servidor ou sistema multiusuário.
- Compatibilidade pretendida com versões atuais de Chrome, Edge, Firefox e Safari; apenas Chromium foi utilizado na verificação automatizada nesta entrega.
