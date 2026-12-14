# Duuda Store — entregas

## Vitrine editorial de boutique
- [x] A página inicial apresenta uma fachada de boutique de luxo em noite chuvosa, com a logo Duuda Store em destaque, Instagram e WhatsApp integrados visualmente à fachada e uma entrada cinematográfica para a loja.
- [x] A home apresenta uma sala de vitrines com aparência tridimensional, sandálias premium tratadas como joias, zoom elegante ao passar o mouse ou clicar, informações básicas e seta para abrir a página completa de sandálias.
- [x] A página inicial apresenta a marca Duuda Store, usa a logo fornecida e combina branco predominante com preto para contraste sem deixar a interface excessivamente clara.
- [x] A navegação principal leva para Sandálias, Roupas, Sobre a Duuda e a área de contato.
- [x] A vitrine é responsiva e apresenta cards de produto com imagem, nome, preço, etiqueta, favorito e ação de adicionar à sacola.
- [x] A home destaca produtos recém-chegados, itens com estoque quase esgotado e uma seleção premium exclusiva de sandálias, com quantidade em estoque visível.
- [x] Sandálias e roupas aparecem em blocos editoriais independentes, com o mesmo nível de destaque e sem depender de links genéricos lado a lado.
- [x] As imagens dos produtos estão armazenadas localmente no projeto para não depender de links externos repetidos ou indisponíveis no computador.

## Catálogo e filtros
- [x] Existe uma página separada para Sandálias e outra para Roupas, com navegação própria e filtros restritos à categoria aberta.
- [x] Roupas podem ser filtradas entre conjunto, camisa, cropped, shorts e calça.
- [x] Sandálias e roupas podem ser filtradas por cor; sandálias usam filtro de material e roupas usam filtro de tecido.
- [x] A vitrine possui busca e ordenação visual por relevância, novidades e preço.

## Produto, sacola e contato
- [x] O detalhe do produto possui galeria para mais de uma foto, descrição, preço, tamanhos disponíveis e indicação de estoque.
- [x] A sacola abre em painel lateral, permite alterar quantidades e mostra o resumo do pedido.
- [x] Ao adicionar uma peça, a sacola abre um provador Three.js com manequins feminino e masculino modelados em geometria paramétrica (corpo torneado, membros afunilados, cabeça, mãos e pés), aplicação automática da roupa com textura do produto e uma única sandália no pé com zoom visual nos pés.
- [x] A adaptação de produto fica invisível na interface: a categoria cadastrada escolhe a região corporal e a primeira foto do item é carregada como textura da camada 3D, preservando a imagem e os detalhes visuais disponíveis.
- [x] O rodapé contém links para o Instagram e WhatsApp informados pela cliente.

## Login e administração visual
- [x] O site possui estado visual de visitante, cliente e administrador.
- [x] O fluxo de login visual aceita a conta administradora gabrielsantossr007@gmail.com em modo de prévia e oferece o login da conta Manus para a próxima etapa de autenticação real.
- [x] O painel administrativo visual permite montar um bloco de produto com nome, categoria, descrição, preço, estoque, tamanhos, cor, material/tecido e múltiplas imagens locais.
- [ ] Conectar o cadastro ao banco, armazenamento de imagens, estoque real e planilha quando essa etapa for solicitada.
- [ ] Definir checkout e regras de pagamento quando a loja estiver pronta para vender.

## Entrada e separação de categorias
- [x] O cabeçalho promocional superior foi removido da home.
- [x] A página inicial mantém a fachada, os destaques e a tela de carregamento; o catálogo geral deixou de ocupar o centro da home.
- [x] `/sandalias` é uma página exclusiva de sandálias, com filtros somente de categoria, cor, material, busca e ordenação.
- [x] `/roupas` é uma página exclusiva de roupas, com filtros somente de categoria, cor, tecido, busca e ordenação.
- [x] O cabeçalho usa navegação real entre `/`, `/sandalias` e `/roupas`; clicar nos links não troca apenas um bloco da mesma página.
- [x] O gesto horizontal navega entre páginas: Home → Sandálias → Roupas ao arrastar da direita para a esquerda; o gesto contrário retorna.
- [x] Botões, links, inputs, selects e áreas horizontais não interceptam o swipe de páginas.
- [x] A entrada tem tela de carregamento, revelação escalonada dos cards e instruções visuais para arrastar para a próxima página.

## Redesign editorial 2026
- [x] Sistema visual reescrito em paleta marfim, tinta e dourado, com tipografia Italiana, Cormorant Garamond, Manrope e IBM Plex Mono.
- [x] Home com fachada de boutique, assinatura da marca, links sociais gravados, vitrine premium em vidro, novidades, últimas unidades, portal de categorias, contato e rodapé.
- [x] Páginas de categoria com hero editorial, busca, filtros da própria categoria, ordenação, grid animado, sacola integrada e navegação por gesto.
- [x] Componentes compartilhados de cabeçalho, rodapé, card, detalhe do produto, sacola e modais de login e administração.
- [x] Catálogo centralizado com silhuetas de caimento, cor de destaque e tipo de salto para o provador.
- [x] Animações de revelação por scroll, ticker, parallax do hero e transições de página.
- [ ] Substituir as imagens de atmosfera por arquivos locais definitivos e revisar o painel administrativo no novo estilo.

## Provador com IA generativa (substitui o manequim 3D)
- [x] O manequim 3D e a dependência `three` foram removidos; a sacola agora usa prova virtual por imagem.
- [x] `server/tryon.ts`: geração assíncrona com jobId, polling a cada 2 s, nova tentativa automática e modelos Gemini 3 Pro / 3.1 Flash.
- [x] Suporte a dois provedores: Google AI Studio (variável `GEMINI_API_KEY`, sem depender da cota da Manus) e serviço de imagens da Manus como padrão/retorno.
- [x] Foto da cliente redimensionada no navegador (máx. 1400 px, JPEG) e enviada só para a geração; resultado salvo em armazenamento privado com URL assinada de 1 hora.
- [x] Instruções por categoria: foto dos pés para sandálias e foto do corpo inteiro para roupas, com boa iluminação.
- [x] Painel da sacola com envio/troca de foto, etapas de geração, resultado por peça, "gerar outra versão", "abrir foto em tamanho real", erro com "tentar de novo" e atalho para o WhatsApp.
- [x] Layout do painel corrigido no desktop e no celular (foto sem cortes, botões visíveis, rolagem interna).
- [x] Sacola, login e modais passaram a abrir em portal no `body`, com bloqueio de rolagem.
- [x] Link "contato" navega para a home e rola até a seção; "STORE" do hero em marfim com sombra.

## Loja conectada ao banco: cadastro, pedidos, avaliações e painel
- [x] Banco MySQL com tabelas `products`, `catalog_options`, `customers`, `orders` e `feedback`, criadas na subida do servidor e semeadas a partir do catálogo.
- [x] Catálogo servido pelo banco (`catalog.list`) com fallback estático; páginas de sandálias e roupas usam produtos e filtros do banco.
- [x] Cadastro da cliente com nome, H/M, forma de contato (WhatsApp ou e-mail), endereço completo e CEP; edição pela conta.
- [x] Conta com histórico de compras, botão de avaliação por pedido e saída da conta.
- [x] Sacola com "finalizar compra": pedido registrado no banco, baixa de estoque, resumo pronto para o WhatsApp e convite para avaliar.
- [x] Avaliação pós-compra com notas de Variedade, Qualidade, Entrega e Atendimento (1 a 5) e três perguntas abertas: mais variedade, produto de interesse e onde melhorar.
- [x] Painel em `/admin` com abas Resumo, Produtos, Opções, Clientes, Pedidos e Avaliações, protegido pela conta de administração.
- [x] Produtos com nome, preço, categoria, cor, material/tecido, tamanhos, estoque, etiqueta, descrição, várias imagens (upload), vídeo, destaque premium, cor de destaque, modelagem/salto e visibilidade.
- [x] Novas opções de filtro (categoria, cor, tecido/material) criadas pelo painel; valores novos usados num produto entram no filtro automaticamente.
- [x] Planilha Excel gerada na hora (Clientes, Pedidos, Avaliações) com botão de download no painel.
- [x] Gráficos do painel: faturamento por mês, produtos mais vendidos, público H/M e médias das notas por seção.
- [x] Modal de produto com vídeo quando cadastrado e selo premium.
- [x] Contas `gabrielsantossr007@gmail.com` e a conta usada no login marcadas como administradoras (extensível por `ADMIN_EMAILS`).
- [x] Login e cadastro próprios por e-mail e senha (sem Manus), com cookie de sessão.
- [x] Favoritos guardados no banco e coração nas vitrines da Home e das categorias.
- [x] Foto de perfil da cliente (upload e recorte no navegador) e painel da conta com favoritos, dados e andamento do pedido.
- [x] Status do pedido com selos na conta e troca no painel de administração.
- [x] Menu de administração por clique direito (PC) ou toque longo (celular): dados, editar, adicionar, favoritar, mover posições e excluir.
- [x] Hero com logo maior, texto menor e links sociais em pílula com ícone do WhatsApp.
- [x] Editor completo do site no painel (aba Site): textos de todas as seções, rodapé, contato, páginas de categoria e troca das imagens de fundo.
- [x] Chave do Google AI Studio configurável pelo painel e usada pelo provador da sacola.
- [x] Correção do menu de clique direito/toque longo em telas baixas.
- [x] Remoção dos textos "peças limitadas" e "estoque limitado".
- [x] Produtos reais cadastrados no lugar dos genéricos, com fotos recortadas das capturas.
- [x] Editor do site separado em Início, Sandálias e Roupas, com cada seção identificada.
- [x] Painel de dados por produto (vendas, faturamento, compradoras, últimos pedidos, gráfico mensal).
- [x] Foto do provador pela galeria ou pela câmera.
- [x] Provedor gratuito de imagem (Cloudflare Workers AI) configurável no painel.
- [x] Sacola transformada em ícone destacado ao rolar e nas páginas de categoria.
- [x] Provador usando FLUX.2 dev com fotos reduzidas a 512 px e prompt reescrito.
- [x] Campo de instruções extras da IA no editor do site.
- [x] Botão de teste da IA na aba Site, com aviso de cota diária.
- [x] Cores por produto com estoque, preço e fotos próprios.
- [x] Catálogo real (11 peças) com preços 119,90 e 169,90.
- [x] Correções do celular: gesto de arraste, toque longo e login ao atualizar.
