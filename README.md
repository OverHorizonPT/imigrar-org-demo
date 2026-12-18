# imigrar.org · demonstração

Repositório de demonstração da repaginação do [imigrar.org](https://imigrar.org), feita entre 10 e 15 de dezembro de 2026. Tem só material visual e descritivo: prints, antes e depois, logos e paleta. **Não tem código.**

![Visão geral do imigrar.org no computador e no celular](prints/visao-geral-computador-e-celular.jpg)

## O que é o site

O imigrar.org é um portal de notícias, vagas de emprego e guias sobre a vida em Portugal, com quase 10 mil artigos. É feito em WordPress. Até 14/12/2026 usava um tema pronto de revista (Newspaper); hoje usa um tema próprio, feito em blocos do WordPress, em que a equipe edita cabeçalho, rodapé, página inicial e modelos direto no painel, sem código.

## Público

- Brasileiros e outros falantes de português que pensam em imigrar para Portugal ou que acabaram de chegar: notícias de imigração, guias práticos, documentos e prazos.
- Quem procura emprego em Portugal (a categoria de vagas é a maior do site).
- Quem já mora lá e acompanha notícias, finanças, turismo, cultura e o dia a dia no país.

## O que foi repaginado

| | Antes | Depois |
|---|---|---|
| Tema | Tema pronto de revista, com construtor próprio | Tema de blocos feito para o site |
| Edição | Construtor do tema e editor clássico | Editor de blocos e editor do site, tudo clicável |
| Cores | Ardósia e âmbar | Paleta "acolhimento": azul royal e dourado |
| Logo | Logo antiga em imagem | Órbita (site todo) e Monograma (topo da página inicial) |
| Imagens | 97% dos artigos sem imagem | Foto ligada ao assunto do título |
| Ilustrações | Nenhuma | Um ícone por tema, no traço do advrayner.com |
| Leitura | Texto corrido | Artigos do Blog e todo post novo em formato de livro |

Outros cuidados:

- **Nada foi gravado nos artigos.** Foto por assunto, ícone e formato de livro são aplicados só na hora de mostrar; o conteúdo dos quase 10 mil artigos ficou como estava.
- **Listas em fichas**: as listas de artigos, que eram só títulos, viraram fichas com foto, título e tempo de leitura.
- **Banners no celular** viram cartão, com foto em cima, texto de verdade embaixo e botão grande na zona do polegar.
- **Carregar mais** sem recarregar a página.
- **Post com senha** fica fora das listas e da navegação entre artigos.

## Decisões de design

### Fontes

- Títulos: **Libre Caslon Text**.
- Texto, menu e botões: **DM Sans**.
- As fontes são servidas pelo próprio site, sem depender do Google Fonts.

### Paleta "acolhimento"

Aprovada em 10/12/2026: azul royal para dar segurança e dourado para dar calor, sobre marfim.

| Papel | Nome | Hex |
|---|---|---|
| Links, subtítulos, botão secundário, faixas | Azul royal | `#1E4BB8` |
| Botão principal (texto marinho), marca-texto, sublinhado | Dourado | `#E2AA4A` |
| Texto, rodapé, cor da logo | Marinho | `#11284B` |
| Fundo | Marfim | `#FBF6EF` |
| Caixas de apoio | Névoa | `#EAF0FB` |

- Tons de passar o mouse e de clique: royal `#183E9A` e `#14337F`; dourado `#EAB95E` e `#CF9636`.
- Proporção de uso: 60% marfim, 20% marinho, 10% névoa, 7% royal, 3% dourado.
- Contraste: dourado nunca como texto em fundo claro (1,94:1); royal nunca sobre marinho; dourado sobre royal só em texto grande (3,66:1).

![Paleta](marca/paleta.png)

### Botões

- Botão principal **dourado, com texto marinho** (por exemplo, "Falar no WhatsApp"); botão secundário de contorno em azul royal.
- Nos banners do celular, o botão fica grande e na zona do polegar.
- Todo botão tem destino, testado clicando.

### Ilustrações

Cada tema (emprego, notícias, imigração, jurídico, finanças, viagem e turismo, cultura, culinária, Portugal, blog, casa, saúde) ganhou um ícone próprio, no traço do advrayner.com. Os ícones aparecem nas categorias, no menu, nas pastas e na página de erro.

![Ilustrações por tema](marca/ilustracoes-por-tema.jpg)

### Formato de livro

Os artigos do Blog e todo post novo saem como página de livro: fonte serifada, letra capitular, recuo de parágrafo e ornamentos entre as partes. O texto não é justificado, para não abrir buracos entre as palavras. No editor, uma chave "Formato livro" liga e desliga, e há modelos prontos ("Livro: abertura", "Livro: citação", "Livro: passo a passo"...) para montar o artigo clicando.

![Modo leitura no computador e no celular](prints/artigo/modo-leitura-computador-e-celular.jpg)

### Regras que valeram no site todo

1. O conteúdo dos artigos não muda.
2. Sem sobretítulos em caixa alta acima dos títulos, sem selos e sem frases de efeito.
3. Um título principal (H1) por página.
4. Texto de pelo menos 16 px (15 no celular), área de toque de 44 px e nada saindo da tela de 320 a 1440 px de largura.
5. Sem texto justificado, nem no formato livro.

## Páginas principais

| Página | Link | Prints |
|---|---|---|
| Início | [imigrar.org](https://imigrar.org/) | [inicio](prints/inicio/) |
| Artigo (formato livro) | qualquer artigo do Blog | [artigo](prints/artigo/) |
| Blog | [/category/blog/](https://imigrar.org/category/blog/) | [categoria](prints/categoria/) |
| Emprego em Portugal (vagas) | [/category/emprego-em-portugal/](https://imigrar.org/category/emprego-em-portugal/) | [antes e depois das vagas](antes-depois/imigrar-vagas.jpg) |
| Notícias | [/category/noticias/](https://imigrar.org/category/noticias/) | |
| Imigração | [/category/imigracao/](https://imigrar.org/category/imigracao/) | |
| Finanças | [/category/financas/](https://imigrar.org/category/financas/) | |
| Portugal | [/category/portugal/](https://imigrar.org/category/portugal/) | |
| Turismo | [/category/turismo/](https://imigrar.org/category/turismo/) | |
| Viagem | [/category/viagem/](https://imigrar.org/category/viagem/) | |
| Cultura | [/category/cultura/](https://imigrar.org/category/cultura/) | |

| Computador | Celular |
|---|---|
| <img src="prints/inicio/inicio-computador-topo.jpg" width="520"> | <img src="prints/inicio/inicio-celular.png" width="220"> |

Mais prints: [artigo no computador](prints/artigo/artigo-computador-topo.jpg), [subtítulos do artigo](prints/artigo/artigo-computador-subtitulos.jpg), [post novo em formato livro](prints/artigo/post-novo-formato-livro-computador.jpg), [categoria Blog](prints/categoria/categoria-blog-computador.jpg), [banners](prints/inicio/banners-computador.jpg) e [categorias populares no tablet](prints/categoria/categorias-populares-tablet-820px.png).

## Antes e depois

Prints feitos na hora de cada mudança, com a página antes e depois na mesma largura de tela. Todos estão em [antes-depois/](antes-depois/).

![Topo da página inicial, antes e depois](antes-depois/imigrar-topo.jpg)

| O que | Arquivo |
|---|---|
| Rodapé | [imigrar-rodape.jpg](antes-depois/imigrar-rodape.jpg) |
| Vagas de emprego | [imigrar-vagas.jpg](antes-depois/imigrar-vagas.jpg) |
| Página inicial no tablet | [antes](antes-depois/imigrar-tablet-antes.jpg) e [depois](antes-depois/imigrar-tablet-depois.jpg) |
| Listas em fichas com foto | [computador](antes-depois/imigrar-fichas-computador.jpg) e [celular](antes-depois/imigrar-fichas-celular.jpg) |
| Formato de livro | [computador](antes-depois/imigrar-livro-computador.jpg) e [celular](antes-depois/imigrar-livro-celular.jpg) |
| Banners no celular | [antes e depois](antes-depois/imigrar-banners-celular.jpg) e [em cartão](antes-depois/imigrar-banners-celular-livro.jpg) |
| Banners refeitos (mesmo texto, foto e destino) | [banners-antes-e-depois.jpg](antes-depois/banners-antes-e-depois.jpg) |
| Banner da Overhorizon | [imigrar-banner-overhorizon.jpg](antes-depois/imigrar-banner-overhorizon.jpg) |
| Categorias no celular | [imigrar-categorias-celular.png](antes-depois/imigrar-categorias-celular.png) |
| Ilustrações por tema | [antes](antes-depois/imigrar-ilustracoes-antes.jpg) e [depois](antes-depois/imigrar-ilustracoes-depois.jpg) |

![Banners antes e depois](antes-depois/banners-antes-e-depois.jpg)

## Marca

- [marca/logos/](marca/logos/): as 6 propostas de logo (clássica, órbita, rede, mosaico, monograma, emblema) e prints da logo e do ícone antigos. Escolhidas: **Órbita** para o site todo e **Monograma** para o topo da página inicial.
- [marca/favicon/](marca/favicon/): ícone do site.
- [marca/paleta.png](marca/paleta.png): a paleta "acolhimento", com a página que mostra cores, papéis e contraste no [computador](marca/paleta-acolhimento-computador.png) e no [celular](marca/paleta-acolhimento-celular.png).
- [marca/ilustracoes-por-tema.jpg](marca/ilustracoes-por-tema.jpg): a prancha com os ícones por tema.

![As 6 propostas de logo](marca/logos/previa-6-logos.jpg)

## Linha do tempo (2026)

- **10/12** Seis propostas de logo e a paleta "acolhimento" aprovadas: Órbita para o site todo e Monograma para o topo da página inicial.
- **14/12** O tema pronto sai e entra o tema de blocos próprio. Foto por assunto nos artigos sem imagem, ícones por tema, formato livro nos artigos do Blog.
- **15/12** Correções da revisão de UI/UX. Todo post novo nasce em formato de livro, com modelos prontos no editor. Títulos e descrições para o Google revistos.
- **16/12** Um só número de WhatsApp no site todo.

## Sobre este repositório

- Só tem README, prints, antes e depois e marca. Não tem código-fonte, CSS, JS, PHP, temas, plugins, backups, bancos de dados, senhas, chaves ou dados de clientes.
- Nenhum print mostra a barra do painel do WordPress.
- Os prints são de quando cada mudança foi publicada; o site no ar é sempre a referência.
- Sites irmãos: [advrayner.com](https://github.com/OverHorizonPT/advrayner-com-demo), [advrayner.site](https://github.com/OverHorizonPT/advrayner-site-demo) e [advrayner.com.br](https://github.com/OverHorizonPT/advrayner-com-br-demo).

Textos, fotos, logos e ilustrações pertencem ao imigrar.org: todos os direitos reservados.
