# distribuChicao: primeira e última milha do e-commerce em São Carlos e Pato Branco

Estudo de 3 de dezembro de 2026. Complementa o [guia para o Chico](index.html), que é a página do site.

## Resumo e recomendação

Comece em São Carlos, pelo ponto de coleta, mas confira o mapa de Agências Shopee antes de gastar na reforma: o mapa do Mercado Livre já mostra uma agência a 454 m do endereço. A entrega local contratada pelo vendedor é a segunda linha a testar, e só se as conversas de dezembro mostrarem pedidos dentro da cidade. As rotas pagas pelas plataformas ficam para depois de haver volume contratado.

- **Cidade:** São Carlos. O imóvel é do Chico e não paga aluguel. A cidade tem 2,7 vezes a população e 3 vezes os MEIs de Pato Branco. Em compensação, já tem 10 Agências Mercado Livre no mapa oficial, uma delas a 454 m do ponto.
- **Elo:** dentro da rede das plataformas, ponto e rotas recebem o que elas tabelam. O único trecho em que o operador combina o preço é a entrega local no mesmo dia, em que coleta e entrega são um trajeto só.
- **Conta:** o ponto sobra R$ 639 a R$ 889 por mês com 100 pacotes por dia. A entrega local de moto empata perto de 19 entregas por dia a R$ 10 e sobra cerca de R$ 2,7 mil por mês com 30. O difícil é chegar a esse volume: pela proporção da população, um vendedor de marketplace com 20 pedidos por dia teria um pedido para São Carlos a cada 40 dias.
- **Rotas de plataforma:** pagam o trabalho de quem dirige. Com motorista contratado, uma rota de carro de R$ 220 fecha em R$ 58 negativos por dia.
- **Trava de contrato:** a Agência Shopee não pode coletar em vendedores, pagar alguém para coletar nem ser motorista da Shopee. Ponto e rotas da Shopee não cabem no mesmo CNPJ, e a entrega contratada pelo vendedor depende de resposta por escrito.
- **Pato Branco:** só com um operador local de confiança. A Shopee tem hub de última milha lá desde novembro de 2024, mas a região soma 200 mil pessoas, contra 520 mil em São Carlos e Araraquara.

Em dezembro, os passos são conferir o mapa de Agências Shopee, perguntar por escrito à Shopee e ao Mercado Livre o que o contrato do ponto permite e conversar com 20 vendedores de São Carlos. Em 15 de janeiro, essas conversas decidem se a entrega local vira piloto. Os valores de receita e custo são premissas declaradas na seção da conta, para trocar pelos números do piloto.

## O que o repositório já é hoje

O repositório descreve um ponto de coleta e postagem em São Carlos, ainda sem operação: é um plano, não um sistema. Em 3 de dezembro de 2026 ele recebeu este estudo, e o guia e o README foram alinhados a ele.

| Arquivo | O que traz |
| --- | --- |
| `index.html` | A página do GitHub Pages: o guia em linguagem simples, atualizado em 03/12/2026, em dez abas: resumo, roadmap, dinheiro (com calculadora), embalagens e impostos, coleta e entrega, local e muro, concorrentes, por que ME, segurança e seguro, sites |
| `estudo-primeira-e-ultima-milha.md` | Este estudo, com as fontes; os dois diagramas ficam em `img/` |
| `README.md` | Plano mestre, versão 3, de 03/12/2026 |
| `guia-para-o-chico.html` | Endereço antigo do guia; só redireciona para o `index.html` |

O que o guia já decidiu:

- **Negócio:** ponto onde o vendedor deixa o pacote e o comprador retira, como agência oficial das plataformas. Sem venda de produtos por enquanto.
- **Endereço:** casa de esquina do Chico, no Jardim São Carlos 5 (CEP 13563-480). Sem aluguel.
- **Empresa:** ME (SLU) no Simples Nacional, com contador. CNPJ em janeiro, muro em fevereiro, candidatura em março, operação em abril de 2027.
- **Dinheiro:** R$ 8.650 a R$ 20.980 até abrir; custo fixo de R$ 700 a R$ 950 por mês; empate em 45 a 60 pacotes por dia com R$ 0,65 por pacote.
- **Equipe:** o Wesley, sem salário no começo.

O que o repositório ainda não cobre, e o que mudou em 3 de dezembro:

- O guia tratava "buscar, embalar e despachar" como ideia futura, sem conta. É exatamente a primeira milha, e este estudo faz essa conta.
- A calculadora só conhece comissão por pacote. Não há veículo, entregador, rota, combustível nem seguro de transporte.
- A receita depende de a plataforma aprovar o ponto e de quanto ela decide pagar. O negócio não controla preço nem volume.
- O README foi reescrito: o prazo, o protocolo cancelado e as atividades da empresa agora batem com o guia.
- Os dados do imóvel e o número do protocolo saíram do README e do guia. Continuam no histórico do Git, que é público.

## Como a cadeia funciona e quem paga

Um pacote vai do vendedor ao comprador por três trechos dentro da rede da plataforma, ou por um trecho só quando o vendedor contrata a entrega. As plataformas trouxeram os três trechos para dentro de casa: no Mercado Livre, [96% das entregas](https://transportemoderno.com.br/2026/10/16/mercado-livre-preve-72-centros-logisticos-no-brasil/) passam pela rede própria e os Correios ficaram com [menos de 5%](https://transportemoderno.com.br/2026/08/21/mercado-livre-reduz-correios-a-menos-de-5-das-entregas/).

![Caminho de um pacote: rede da plataforma e entrega local](img/estudo-cadeia.png)

Na rede da plataforma, o ponto e as rotas recebem o valor que ela tabela e o volume que ela manda. Na entrega local, o vendedor contrata quem entrega, e o preço é combinado com ele.

- **Primeira milha:** o pacote sai do vendedor por coleta no endereço ou por postagem em um ponto. A Shopee informa [mais de 5 mil agências](https://www.tecnologistica.com.br/noticias/estrutura/21698/shopee-aumenta-em-mais-de-60-numero-de-centros-de-distribuicao-no-brasil-em-2026/) e mais de 200 centros de primeira e última milha no país.
- **Transferência:** caminhões levam os pacotes entre centros. A Shopee [exige](https://spx.com.br/en/driver/motorista-de-transferencia.html) RNTRC, rastreador e inscrição estadual, o que tira esse trecho do alcance de quem começa.
- **Última milha:** do centro local ao comprador, em rotas de moto, carro ou van. A Shopee informa mais de 45 mil motoristas parceiros.
- **Entrega local:** no Envios Flex e na Shopee Entrega Direta, o pedido não passa por centro nenhum. O entregador contratado pelo vendedor coleta e entrega no mesmo dia.

## Portas de entrada

Há três tipos de porta, e a diferença está em quem paga: a plataforma paga o ponto e as rotas, e o vendedor paga a entrega local. Onde não há tabela oficial, o valor vem de guias e relatos de 2026 e serve só de referência.

| Porta | Elo | Quem paga | Referência de valor | Exigência principal |
| --- | --- | --- | --- | --- |
| [Agência Shopee](https://spx.com.br/br/shopee-agency/seja-uma-agencia-shopee.html) | Ponto: postagem, retirada e devolução | Shopee | R$ 0,70 por pacote até 500 no mês, caindo por faixa até R$ 0,20; devolução R$ 0,80 ([tabela](https://help.shopee.com.br/portal/4/article/147066-%5BPerguntas-Frequentes%5D-Tudo-Sobre-as-Ag%C3%AAncias-Shopee)) | CNPJ com CNAE de armazenagem, inscrições estadual e municipal, câmeras com 15 dias de imagem |
| [Agência Mercado Livre](https://hunterhub.com.br/blog/como-ser-ponto-de-coleta-mercado-livre/) | Ponto | Mercado Livre | Não publicada; um guia cita [a partir de R$ 0,40](https://sellsync.ai/pt/blog/quanto-ganha-ponto-entrega-mercado-livre/) | Loja no térreo, 4 m² livres, duas pessoas, segunda a sexta, CNPJ ou MEI |
| [Jadlog Pickup](https://clickpetroleoegas.com.br/lojista-que-abriu-uma-ferragem-ha-4-meses-vira-ponto-da-jadlog-e-recebe-devolucoes-da-shein-e-do-tiktok-shop-por-cerca-de-r-0-60-o-pacote-depois-de-a-shopee-nao-responder-btl96-mhbb01/) | Ponto de Shein, TikTok Shop e outros | Jadlog | Cerca de R$ 0,60 por pacote, no relato de um lojista | CNPJ (MEI serve) e declarar redes concorrentes |
| [Coleta Shopee](https://spx.com.br/br/motorista-parceiro-de-coleta.html) | Primeira milha: do vendedor ao centro logístico | Shopee | Valor por rota, visto no aplicativo; pagamento semanal | CNPJ com RNTRC ligado ao veículo; Fiorino, van, HR ou VUC |
| Coleta Mercado Livre | Primeira milha | Mercado Livre | Em São Carlos, uma [vaga de maio de 2026](https://api.novolante.com.br/Vaga/Detalhe/7879) de coleta e entrega paga diária de R$ 135,69 a motorista MEI, em van da empresa | Sem cadastro público: quem coleta é transportadora contratada |
| [Entrega Shopee](https://spx.com.br/br/driver/seja-um-motorista-parceiro.html) | Última milha | Shopee | [R$ 200 a R$ 300 por rota](https://www.serasa.com.br/renda-extra/quanto-ganha-entregador-shopee/) de carro | MEI no nome de quem dirige, CNH com EAR; moto, carro, Fiorino ou van |
| [Envios Extra](https://vidademotorista.com.br/guia-mercado-envios-extra/) | Última milha do Mercado Livre | Mercado Livre | [R$ 112 a R$ 240 por rota](https://www.jornalcruzeiro.com.br/tendencias/valor-que-mercado-livre-shopee-e-amazon-pagam-por-entrega-qual-vence/) de carro | MEI com CNAE de entrega, veículo de até 15 anos |
| [Amazon DSP](https://mundologistica.com.br/noticias/programa-de-logistica-da-amazon-auxilia-no-desenvolvimento-de-empreendedores-brasileiros) | Última milha com frota | Amazon | Em 2023: faturamento de R$ 150 mil a R$ 350 mil e lucro de R$ 12 mil a R$ 22 mil por mês | Investimento inicial de R$ 45 mil; 28 parceiros em 14 cidades, nenhuma delas São Carlos ou Pato Branco |
| [Envios Flex](https://hunterhub.com.br/blog/mercado-envios-flex/) | Entrega local, do vendedor ao comprador | Vendedor | O comprador paga R$ 7,99 a R$ 11,99 e o Mercado Livre repassa tudo ao vendedor em itens abaixo de R$ 79 | Cadastro como empresa de entregas; o preço é combinado com o vendedor |
| [Shopee Entrega Direta](https://hunterhub.com.br/blog/shopee-entrega-direta/) | Entrega local | Vendedor | A Shopee repassa R$ 10 por entrega ao vendedor fora das regiões de São Paulo e Rio | Vendedor com CNPJ, 20 vendas em 30 dias e nota 4,5 |

- A Shopee [lista](https://help.shopee.com.br/portal/4/article/173464-%5BCadastro%5D-Em-quais-cidades-est%C3%A1-dispon%C3%ADvel-a-entrega-como-Motorista-Parceiro-Shopee) São Carlos, Araraquara, Pato Branco e Francisco Beltrão no programa de entregadores.
- O Envios Extra tem mais de 800 localidades na lista, mas só o aplicativo mostra se há rota em São Carlos.
- Preço real de entrega local: a [Federal Flex](https://www.federalflex.com.br/), de Brasília, cobra R$ 11,99 a R$ 13,99 por pacote de até 40 cm, com coleta grátis no vendedor.
- Portas sem valor publicado: [Loggi Pontos](https://mundologistica.com.br/noticias/loggi-busca-pontos-parceiros-para-ampliar-conexao-logistica), [transportadora parceira da Loggi](https://www.loggi.com/fazer-entregas/transportadoras-parceiras), [Ponto de Coleta dos Correios](https://www.correios.com.br/parceria) e [franquia Jadlog](https://franquias.portaldofranchising.com.br/franquia-jadlog/), esta a partir de R$ 36 mil.
- O [Amazon Hub Delivery](https://exame.com/negocios/quer-ganhar-renda-extra-com-a-amazon-pequenos-negocios-se-tornam-canais-de-entregas-em-comunidades/) paga pequenos negócios para entregar no bairro, até R$ 30 mil por ano. Está em expansão na Grande São Paulo.

### O que o contrato da Agência Shopee trava

Os [termos do ponto](https://help.shopee.com.br/portal/4/article/148797-%5BPol%C3%ADticas%5D-Termos-e-Condi%C3%A7%C3%B5es-de-Ponto-de-Distribui%C3%A7%C3%A3o-SHPX) listam como conduta grave, sujeita a rescisão:

- a "Coleta de pacotes em Sellers (vendedores)";
- pagar motorista ou terceiro para coletar em vendedores e trazer à agência;
- levar pacotes aos centros da Shopee em veículo próprio ou contratado;
- a agência atuar como motorista da Shopee;
- receber qualquer valor para entregar ou receber pacotes de retirada e devolução.

O mesmo contrato não exige exclusividade, então o ponto pode atender Mercado Livre, Jadlog e outros. A Shopee pode mudar a tarifa com 30 dias de aviso e encerrar a parceria a qualquer momento. Pacote perdido, danificado ou furtado no ponto é reembolsado pelo valor declarado.

Não consegui abrir os termos das Agências Mercado Livre, que bloqueiam leitura automática. A pergunta sobre coleta e entrega pelo mesmo CNPJ precisa ir a eles por escrito.

## São Carlos × Pato Branco

São Carlos é o mercado maior e já tem o imóvel. Pato Branco tem a mesma porta da Shopee aberta, em pouco mais de um terço do tamanho.

| Indicador | São Carlos (SP) | Pato Branco (PR) |
| --- | --- | --- |
| População | 266,4 mil | 97,8 mil |
| Com a cidade vizinha de porte | 519,9 mil com Araraquara | 200,1 mil com Francisco Beltrão |
| PIB por habitante | R$ 72,1 mil | R$ 63,4 mil |
| Empregos formais | 97,5 mil | 37,7 mil |
| Salário médio | R$ 4,4 mil | R$ 3,6 mil |
| MEIs ativos em dezembro de 2025 | 27.364 | 9.049 |
| Frota de veículos | 207,3 mil | 73,9 mil |
| Piso de pedidos de e-commerce por dia | cerca de 1.840 | cerca de 680 |
| Agências Mercado Livre no mapa oficial | 10 na busca a partir do ponto, a mais próxima a 454 m | 3 na cidade, duas delas no Centro |
| Pontos dos Correios | 5: uma agência própria, duas franqueadas e duas comunitárias nos distritos | 3: uma própria, uma franqueada e uma comunitária em distrito |
| Mercado Livre | [Centro regional](https://saocarlosemrede.com.br/centro-de-logistica-sao-carlos/) em Água Vermelha, na SP-318; a unidade local contrata motoristas de coleta e entrega | Sem fonte aberta que confirme base na cidade |
| Shopee | Cidade no programa de entregadores; [centro de 23 mil m²](https://saocarlosemrede.com.br/shopee-ibitinga/) em obra em Ibitinga em 2025 | [Hub de última milha](https://mundologistica.com.br/noticias/shopee-inaugura-seis-hubs-logisticos-no-parana) aberto em novembro de 2024 |
| Imóvel | Casa do Chico, sem aluguel | Nenhum |

População, PIB, emprego, MEIs e frota vêm da Caravela, que reproduz IBGE, RAIS, Receita Federal e Denatran sem ano na maioria dos indicadores: [São Carlos](https://www.caravela.info/municipios/sp/sao-carlos-sp), [Pato Branco](https://www.caravela.info/municipios/pr/pato-branco-pr), [Araraquara](https://www.caravela.info/municipios/sp/araraquara-sp) e [Francisco Beltrão](https://www.caravela.info/municipios/pr/francisco-beltrao-pr).

- **Piso de pedidos:** a [Abiacom](https://mercadoeconsumo.com.br/16/02/2026/ecommerce/e-commerce-cresce-15-no-brasil-e-se-aproxima-de-r-260-bilhoes-em-2026/) prevê 460,87 milhões de pedidos em 2026. Divididos pelos [213,4 milhões de habitantes](https://agenciagov.ebc.com.br/noticias/202508/populacao-estimada-do-pais-chega-a-213-4-milhoes-de-habitantes-em-2025), dão 2,16 pedidos por habitante por ano. A conta por dia usa 312 dias de entrega.
- **Por que é piso:** só o Mercado Livre vendeu [2,9 bilhões de itens](https://transportemoderno.com.br/2026/08/21/mercado-livre-reduz-correios-a-menos-de-5-das-entregas/) em 12 meses nos países onde opera. O fluxo real de pacotes é bem maior que o da conta.
- **Vendedores:** das 767 empresas abertas em São Carlos de janeiro a outubro de 2026, 209 declararam atuar pela internet. A página de Pato Branco não traz esse dado.
- **Mercado Livre em Pato Branco:** o título de uma reclamação pública cita um centro de distribuição na cidade. Não consegui abrir a página, então fica como pista a conferir.
- **Concorrência de pontos:** os mapas do Mercado Livre, dos Correios e da Pegaki foram conferidos pelo Wesley em 3 de dezembro de 2026, e o detalhe está logo abaixo. Falta o mapa de Agências Shopee, nas duas cidades.

### Pontos que já existem

Já há uma Agência Mercado Livre a 454 m do endereço do ponto, aberta também aos sábados e domingos. As distâncias são as do mapa oficial, em linha reta, na busca que o Wesley fez em 3 de dezembro de 2026. Assumi que a busca partiu do CEP do ponto, como o guia orienta.

| Agência Mercado Livre em São Carlos | Distância do ponto | Fim de semana |
| --- | --- | --- |
| Digypel, São Carlos 3 | 454 m | Sábado até 15h e domingo das 10h às 12h |
| Efeito Matte, Jardim Jockey Clube | 2,4 km | Fechada |
| Rua Miguel Petroni, 1535 | 2,5 km | Sábado até 13h |
| Comercial Arcoville, Residencial Arcoville | 2,9 km | Sábado até 12h |
| Carregue, Centro | 4 km | Sábado até 13h |
| Bella Essência, Vila Costa do Sol | 4,8 km | Sábado até 13h |
| Patota Brinquedos, Vila Prado | 4,9 km | Sábado até 13h |
| Couple Decor, Avenida Sallum | 6 km | Sábado até 15h |
| Qualita Refrigeração, Jardim Brasil | 6,2 km | Sábado até 12h30 |
| Freitas Comercial Eletrônica, Jardim Tangará | 7,3 km | Sábado até 12h |

- **O que isso muda:** a plataforma olha se falta ponto na região, e quem posta ou retira escolhe o mais perto. Com uma agência a 454 m, a aprovação do Mercado Livre nesse endereço fica menos provável e o volume, se vier, se divide.
- **Correios:** São Carlos tem cinco pontos. O mais próximo do endereço, a AGF Costa do Sol, fica a cerca de 3,7 km em linha reta, pela minha conta com as coordenadas do mapa. É uma rede sem ponto perto do bairro.
- **Pegaki:** o mapa mostra pelo menos dois pontos, no Centreville e na Vila Prado.
- **Pato Branco:** três Agências Mercado Livre, duas no Centro e uma no Cristo Rei, esta aberta de segunda a sábado até 21h e aos domingos. Há três pontos dos Correios na cidade e mais duas agências em Francisco Beltrão.
- **Shopee:** o mapa de agências ainda não foi conferido. É ele que decide se o ponto se sustenta nesse endereço.

Pato Branco só entra com alguém de confiança morando lá, porque o negócio é de balcão e de rua. O roteiro seria o mesmo: mapas de agências, perguntas por escrito e conversas com vendedores antes de qualquer gasto.

## Primeira milha ou última milha

Dentro da rede das plataformas, nenhuma das duas é bom começo para uma empresa pequena. O começo é o ponto. A entrega local, que faz a coleta e a entrega para o vendedor sem centro logístico no meio, é a única porta com preço próprio, mas depende de um volume que a cidade talvez não tenha.

| Caminho | Quem define o preço | Receita de referência | Para começar | Risco principal | Convive com o ponto? |
| --- | --- | --- | --- | --- | --- |
| Ponto de coleta, base do guia | Plataforma | R$ 0,20 a R$ 0,70 por pacote | Reforma leve e equipamentos, já orçados | Aprovação e volume dependem da plataforma, e já há Agência Mercado Livre a 454 m | É o próprio ponto |
| Primeira milha paga pela plataforma, a Coleta Shopee | Plataforma | Valor por rota, visto no aplicativo | Fiorino ou van, RNTRC e seguros de transporte | Valor da rota desconhecido antes do cadastro | Não com a Agência Shopee no mesmo CNPJ |
| Última milha paga pela plataforma | Plataforma | R$ 112 a R$ 300 por rota de carro; R$ 550 por dia no [relato de um motorista](https://clickpetroleoegas.com.br/r-550-por-dia-em-rota-de-fiorino-entregador-diz-que-fez-r-2-750-em-5-dias-abasteceu-3-vezes-gastou-r-800-de-diesel-e-mostra-os-r-1-950-que-ficaram-na-semana-antes-dos-outros-btl96/) do Mercado Livre | Veículo e motorista; nos aplicativos, MEI no nome de quem dirige | Margem perto de zero com motorista contratado | Não para pacotes Shopee |
| Entrega local contratada pelo vendedor | Operador e vendedor | R$ 12 a R$ 14 por pacote em um operador de Brasília; R$ 10 na conta deste estudo | Entregador com moto e baú; cadastro como empresa de entregas do Flex | Volume local desconhecido | A confirmar por escrito com Shopee e Mercado Livre |

Por que a entrega local é a segunda linha a testar:

1. **O cliente existe.** O Mercado Livre só oferece [coleta no endereço](https://ecommercenapratica.com/blog/mercado-envios-coleta/) a quem vende, em geral, mais de 20 pedidos por dia. Abaixo disso, o vendedor posta em agência ou usa o Flex.
2. **A plataforma ajuda a pagar.** Em itens abaixo de R$ 79, o Mercado Livre repassa ao vendedor os R$ 7,99 a R$ 11,99 cobrados do comprador, e a Shopee repassa R$ 10 por entrega. Com o operador a R$ 10, o vendedor fica entre R$ 2 de sobra e R$ 2 de custo por entrega.
3. **A qualidade vira o produto.** O anúncio ganha o selo de entrega no mesmo dia, e o vendedor precisa de 97% de envios corretos na semana para manter a melhor exposição.
4. **A mesma moto serve fora das plataformas.** Loja própria e comércio da cidade contratam a entrega sem depender de aprovação de ninguém.

O limite dela é o volume. A conta de proporção abaixo não é medida, mas indica que ele é pequeno:

- São Carlos tem cerca de 0,12% da população do país. Um vendedor de marketplace com 20 pedidos por dia teria, nessa proporção, um pedido para a própria cidade a cada 40 dias.
- Para chegar às 19 entregas do empate só com marketplace, seriam precisos cerca de 760 vendedores desse porte. Se o selo de entrega no mesmo dia multiplicar por dez os pedidos locais, ainda seriam cerca de 76.
- O volume teria de vir do comércio da cidade que vende por WhatsApp ou loja própria, onde todo pedido é local. Ali a concorrência são os serviços de motoboy, que este estudo não levantou.

Por que as rotas de plataforma ficam para depois:

- **A conta não fecha com motorista contratado.** A rota paga o trabalho de quem dirige, como mostra a seção da conta.
- **Os aplicativos pedem MEI no nome de quem dirige.** O titular de uma ME não pode ter MEI, então essas rotas não entram na empresa. Vale confirmar a regra com o contador.
- **A Coleta Shopee aceita empresa, mas colide com o ponto.** É a rota certa para uma segunda fase, em um CNPJ que não seja Agência Shopee e só depois de resposta escrita da Shopee.
- **Itens a partir de R$ 79 pesam no vendedor.** Neles o Mercado Livre repassa só até 10% da tarifa, e a entrega local fica mais difícil de vender.

Se o Mercado Livre também proibir ponto e entrega no mesmo CNPJ, a escolha passa a ser entre os dois. Pela conta, a entrega local rende mais por mês se o volume existir. O ponto é o caminho de menor risco, e vale também pela vitrine e pelo fluxo de vendedores na porta.

## Estrutura do negócio

A estrutura do guia serve: ME (SLU) no Simples Nacional, com contador. O que muda é o CNPJ nascer também com as atividades de entrega e o ponto ficar separado do transporte onde o contrato exige. Não sou contador nem advogado; o quadro reúne o que as fontes dizem, para levar a eles.

| Tema | O que as fontes dizem | O que decidir |
| --- | --- | --- |
| Atividades (CNAE) | A Shopee pede CNAE de armazenagem para o ponto: 5211-7/99, 5211-7/01 ou 5211-7/02. Para entrega, [Shopee](https://spx.com.br/br/driver/seja-um-motorista-parceiro.html) e Mercado Livre aceitam 4930-2/01, 4930-2/02, 5320-2/01, 5320-2/02 e 5229-0/99 | Abrir com o de armazenagem e os de entrega; confirmar se mudam o grau de risco do licenciamento |
| Imposto no Simples | Serviço dentro do município entra, em regra, no Anexo III. No transporte de carga entre municípios, [o ISS dá lugar ao ICMS](https://www.portaltributario.com.br/guia/simples_transportes1.htm) (LC 123/2006, art. 18, § 5º-E) | Pedir um quadro por receita: comissão do ponto, entrega em São Carlos, entrega em Ibaté e Araraquara, venda de embalagem |
| Prazo de recebimento | A Shopee paga o ponto contra nota de serviço emitida do dia 1 ao 7, 30 dias depois do dia 7 | Reservar caixa: o dinheiro de cada pacote chega de 5 a 10 semanas depois |
| Reforma tributária | Em 2027 a empresa do Simples [escolhe](https://mundologistica.com.br/noticias/transportadoras-simples-nacional-ibs-cbs) recolher CBS e IBS na guia única ou à parte. O cliente aproveita cerca de 3% a 6% de crédito no primeiro caso e 26% a 28% de fornecedor do regime regular. Há nova janela de opção em março de 2027 | Pesa pouco se o cliente for vendedor do Simples; pesa se for transportadora grande |
| RNTRC | Transporte remunerado de carga de terceiros exige [registro na ANTT](https://www.gov.br/antt/pt-br/assuntos/cargas/rntrc-1/requisitos): transporte como atividade do CNPJ, responsável técnico com 3 anos de experiência ou curso, um veículo na categoria aluguel e capacidade financeira. O [FAQ antigo](http://appweb2.antt.gov.br/carga/rodoviario/faq.asp) fala em carga útil de 500 kg ou mais | Tratar como necessário quando entrar Fiorino ou van; a Coleta Shopee exige |
| Seguros de transporte | Desde 1º de julho de 2026, quem tem RNTRC [precisa manter](https://mundologistica.com.br/noticias/regras-antt-seguros-obrigatorios-transporte-cargas-entram-em-vigor) RCTR-C, RC-DC e RC-V | Cotar junto com o seguro do ponto, que o guia já prevê |
| Moto | Entregador com carteira assinada recebe [adicional de periculosidade](https://sbtnews.sbt.com.br/noticia/economia/motociclistas-com-carteira-assinada-passam-a-receber-adicional-de-periculosidade-a-partir-desta-sexta) de 30% desde 3 de abril de 2026. O motofrete tem lei própria (Lei 12.009/2009) | Somar à conta se o entregador for empregado; perguntar à Prefeitura se há licença local |
| Entregador autônomo | O STF [ainda não julgou](https://advreview.com/blog/motorista-de-aplicativo-vinculo-emprego-stf) o vínculo no trabalho por aplicativo (Tema 1.291), e o projeto de lei em tramitação cobre só veículos de quatro rodas | Contrato por entrega, sem exclusividade nem jornada fixa; revisar com advogado trabalhista |

- **Um CNPJ no começo.** Ponto e entrega local ficam juntos só se Shopee e Mercado Livre confirmarem por escrito. Para a Coleta Shopee seria preciso outro CNPJ, e o contrato do ponto cita troca de CNPJ entre as condutas graves.
- **Pessoas.** O Mercado Livre pede duas pessoas na loja. Quem sai para entregar não pode ser uma delas, então o entregador é uma terceira pessoa desde o piloto.
- **Veículo.** O piloto usa entregador que já tem moto e baú, pago por dia. Compra de veículo só depois do marco de março.
- **Contrato com o vendedor.** Uma página com área atendida, horário de corte, preço por pacote, prova de coleta e de entrega por leitura da etiqueta, regra de reentrega e teto de indenização pelo valor da nota.
- **Dados pessoais.** Etiqueta tem nome e endereço do comprador. O que o aplicativo próprio guardar segue a LGPD.

## Conta por pacote e por rota

Com gente contratada, a entrega local é a linha que mais sobra: empata perto de 19 entregas por dia e rende R$ 2.675 por mês com 30. As rotas de plataforma só sobram de verdade quando o dono dirige.

| Linha | Receita por dia | Custos e imposto por dia | Sobra por dia | Sobra por mês |
| --- | --- | --- | --- | --- |
| Ponto: 100 pacotes a R$ 0,65 | R$ 65 | Imposto R$ 4; fixo de R$ 700 a R$ 950 por mês |  | R$ 639 a R$ 889 |
| Entrega local de moto: 20 entregas a R$ 10 | R$ 200 | Entregador R$ 150, moto R$ 29, imposto R$ 12 | R$ 9 | R$ 231 |
| Entrega local de moto: 30 entregas a R$ 10 | R$ 300 | Entregador R$ 150, moto R$ 29, imposto R$ 18 | R$ 103 | R$ 2.675 |
| Entrega local de moto: 40 entregas a R$ 10 | R$ 400 | Entregador R$ 150, moto R$ 29, imposto R$ 24 | R$ 197 | R$ 5.119 |
| Rota de carro de R$ 220, dono dirige | R$ 220 | Carro R$ 79, fixo do veículo R$ 50, imposto R$ 13 | R$ 78 | R$ 2.021 |
| Rota de carro de R$ 220, motorista contratado | R$ 220 | Os mesmos, mais diária de R$ 136 | R$ 58 negativos | R$ 1.507 negativos |
| Rota de R$ 550 com HR a diesel, dono dirige | R$ 550 | Diesel R$ 160, manutenção R$ 63, fixo do veículo R$ 120, imposto R$ 33 | R$ 175 | R$ 4.537 |
| Rota de R$ 550 com HR a diesel, motorista contratado | R$ 550 | Os mesmos, mais diária de R$ 136 | R$ 39 | R$ 1.009 |

Premissas, todas para trocar pelos números do piloto:

- **Mês e imposto:** 26 dias de trabalho e provisão de 6%, as mesmas hipóteses do guia.
- **Combustível:** gasolina a R$ 6,47 e diesel a R$ 7,26 por litro, [média da ANP](https://terrabrasilnoticias.com/2026/11/anp-aponta-preco-da-gasolina-em-r-647-e-etanol-a-r-429/) de 15 a 21 de novembro de 2026.
- **Moto:** 30 km por litro e R$ 0,20 por km de manutenção, o meio das faixas de uma [calculadora de entregadores](https://guiadeeconomiapessoal.com.br/shopee-ou-mercado-livre-para-entregar-2026/). Dá R$ 0,42 por km, em 70 km por dia.
- **Carro ou Fiorino:** 11 km por litro e R$ 0,40 por km de manutenção. Dá R$ 0,99 por km, em rota de 80 km.
- **Entregador de moto:** R$ 150 por dia, valor de exemplo de um [guia do Flex](https://cargoos.com.br/blog/envios-flex-mercado-livre). É hipótese, não cotação de São Carlos.
- **Motorista:** diária de R$ 135,69, da vaga do Mercado Livre em São Carlos. O ajudante da mesma vaga custa mais R$ 75,25.
- **Rota de R$ 550:** relato de um motorista do Mercado Livre, com R$ 800 de diesel em cinco dias e 113 a 130 km por dia.
- **Fixo do veículo:** R$ 50 por dia no carro e R$ 120 na HR, para seguro, depreciação e impostos. São hipóteses minhas, sem cotação.

O que a conta mostra:

- **Rota de plataforma remunera o volante.** Com diária de motorista, a rota de carro precisaria pagar R$ 282 para empatar. Com ajudante, a rota de R$ 550 fica R$ 36 negativa por dia.
- **Escala não muda muito.** Os números da própria Amazon para um parceiro com frota dão lucro de 6% a 8% do faturamento.
- **O preço da entrega local é a alavanca.** A R$ 12, o empate cai para cerca de 16 entregas por dia. A R$ 9, sobe para cerca de 21. Nenhum desses volumes foi medido em São Carlos.
- **A comissão do ponto cai com o volume.** Pela tabela da Shopee, 100 pacotes por dia em um só serviço pagam R$ 1.450 por mês, e não R$ 1.690. Postagem e retirada contam em faixas separadas, o que melhora a média.
- **Fora da conta:** o tempo do Wesley, seguro de transporte e compra de veículo. Nenhum foi cotado.

## Tecnologia

O repositório hoje é um guia com calculadora. Para operar entrega, ele precisa registrar cada pacote e cada parada, e a ordem abaixo acompanha o piloto.

1. **Calculadora, em dezembro.** Trocar a comissão fixa de R$ 0,65 pela tabela por faixa da Shopee e acrescentar as linhas de entrega local e de rota. A função `modelo()` do guia já isola a conta e aceita novos parâmetros.
2. **Cadastro de vendedores, em dezembro.** Uma tabela com endereço, plataformas, pedidos por dia, valor médio do item e se já usa Flex ou Entrega Direta. É o resultado das 20 conversas.
3. **Registro de eventos, no piloto.** Página de celular que lê a etiqueta e grava coletado, saiu para entrega, entregue ou insucesso, com hora e foto. No Flex a leitura oficial é no aplicativo do Mercado Livre; o registro próprio serve de prova e de base da cobrança.
4. **Rota, no piloto.** Até umas 30 paradas, dá para ordenar à mão no mapa. Acima disso, um roteirizador aberto, como OR-Tools ou VROOM sobre OSRM.
5. **Cobrança, no piloto.** Extrato semanal por vendedor, tirado do registro de eventos, e nota de serviço emitida por API.
6. **Painel, a partir de abril.** Entregas por dia e por vendedor, entregas no prazo, insucessos, custo por parada e receita por km. A régua de qualidade vem do Flex: 97% de envios corretos na semana.
7. **Higiene do repositório.** Os dados do imóvel e o protocolo saíram do README e do guia em 3 de dezembro de 2026, mas seguem no histórico do Git. Daqui em diante, nunca subir dado de vendedor ou de comprador.

## Plano e marcos de decisão

O plano segue o calendário do guia, com o ponto abrindo em 1º de abril. A entrega local entra como teste condicionado: as conversas de dezembro decidem em 15 de janeiro se há piloto, e o piloto decide em 15 de março se ela continua.

![Plano de dezembro de 2026 a junho de 2027, com os marcos de decisão](img/estudo-plano.png)

Se o marco de janeiro não passar, o piloto e o marco de março saem do plano e o resto segue igual. Se passar, o piloto termina antes da abertura do ponto, e a decisão de março sai com seis semanas de números.

- **Dezembro, nesta ordem:** mapa de Agências Shopee no CEP do ponto, consulta de viabilidade já com os CNAEs de entrega, perguntas por escrito às duas plataformas e 20 conversas com vendedores.
- **Marco de 15 de janeiro:** o piloto só acontece se as conversas apontarem pelo menos 20 entregas por dia dentro de São Carlos, somando vendedores de marketplace e comércio local.
- **Piloto, de 1º de fevereiro a 12 de março:** 10 vendedores, um entregador pago por dia, coleta até o horário de corte e entrega até a noite, só em São Carlos.
- **Marco de 15 de março:** a entrega local segue se a última quinzena do piloto fechar com média de 20 entregas por dia, acima do empate, e 97% no prazo. Abaixo disso, ela para e o ponto abre sozinho, como no guia.
- **Marco de 30 de junho:** com três meses de ponto, decidir sobre a Coleta Shopee em outro CNPJ e sobre repetir o modelo em Pato Branco.
- **Se as plataformas disserem não:** só há escolha a fazer se o piloto acontecer. Nesse caso a candidatura do ponto espera o marco de março, que decide entre ponto e entrega.

## Riscos e o que validar

O risco mais próximo é o bairro já estar atendido: há Agência Mercado Livre a 454 m do ponto. Depois vêm montar a entrega em cima de um contrato que a proíbe e não haver pedidos locais suficientes. Os três se conferem em dezembro, antes de qualquer gasto novo.

| Risco | Por que importa | Como validar |
| --- | --- | --- |
| Bairro já atendido | Há Agência Mercado Livre a 454 m, e a plataforma olha se falta ponto na região | Conferir o mapa da Shopee no CEP do ponto antes da reforma; perguntar ao Mercado Livre se abre outra agência no bairro |
| Contrato do ponto proíbe coletar ou entregar | Na Shopee é conduta grave, com rescisão | Perguntar por escrito à Shopee e ao Mercado Livre se o mesmo CNPJ pode ser ponto e empresa de entregas do Flex e da Entrega Direta |
| Poucos pedidos locais | A conta precisa de cerca de 19 entregas por dia, e a proporção da população indica poucos pedidos locais por vendedor | 20 conversas com vendedores: quantos pedidos saem para São Carlos, Ibaté e Araraquara, e de que valor |
| Plataforma muda a regra | A Shopee altera a tarifa com 30 dias de aviso e encerra a parceria quando quiser | Não depender de uma só: ponto em mais de uma rede, entrega para loja própria e comércio local |
| Aprovação do ponto demora | Um lojista relatou meses sem resposta da Shopee, enquanto a Jadlog respondeu rápido | Candidatar-se também ao Jadlog Pickup e ao Loggi Pontos |
| Vínculo de emprego do entregador | Diária fixa, exclusividade e jornada aproximam o contrato de um emprego | Advogado trabalhista antes do piloto |
| Perda ou furto de pacote | O ponto reembolsa o valor declarado; na rua, o risco é do operador | Seguro cotado para guarda e para transporte; teto de indenização no contrato com o vendedor |
| Duas pessoas na loja | Exigência do Mercado Livre que o guia ainda não custeia | Decidir quem atende o balcão antes da candidatura |
| Uso do imóvel | Sem a resposta da Prefeitura, nada de reforma grande | Consulta de viabilidade já com os CNAEs de armazenagem e de entrega |

O que não consegui conferir:

- Mapa de Agências Shopee nas duas cidades, que só abre no navegador. O do Mercado Livre foi conferido pelo Wesley em 3 de dezembro de 2026.
- Tarifa por pacote e termos de contrato das Agências Mercado Livre.
- Se o Envios Extra tem rotas em São Carlos e quanto paga a Coleta Shopee na região.
- Preço de entregador, de moto usada e de seguro de transporte em São Carlos.
- Serviços de motoboy que já atendem o comércio de São Carlos, e o preço deles.
- Base do Mercado Livre em Pato Branco.

## Fontes

Páginas abertas em 3 de dezembro de 2026. Guias e relatos de terceiros servem de referência, não de tabela oficial.

- **Repositório:** [wesleyzilva/distribuChicao](https://github.com/wesleyzilva/distribuChicao), lido na versão de 18/11/2026 e atualizado em 03/12/2026 junto com este estudo.
- **Shopee, páginas oficiais:** [seja uma agência](https://spx.com.br/br/shopee-agency/seja-uma-agencia-shopee.html), [perguntas sobre agências](https://help.shopee.com.br/portal/4/article/147066-%5BPerguntas-Frequentes%5D-Tudo-Sobre-as-Ag%C3%AAncias-Shopee), [termos do ponto](https://help.shopee.com.br/portal/4/article/148797-%5BPol%C3%ADticas%5D-Termos-e-Condi%C3%A7%C3%B5es-de-Ponto-de-Distribui%C3%A7%C3%A3o-SHPX), [cidades do programa de entregadores](https://help.shopee.com.br/portal/4/article/173464-%5BCadastro%5D-Em-quais-cidades-est%C3%A1-dispon%C3%ADvel-a-entrega-como-Motorista-Parceiro-Shopee), [motorista parceiro](https://spx.com.br/br/driver/seja-um-motorista-parceiro.html), [coleta](https://spx.com.br/br/motorista-parceiro-de-coleta.html), [transferência](https://spx.com.br/en/driver/motorista-de-transferencia.html).
- **Mercado Livre, guias e imprensa:** Hunter HUB sobre [ponto de coleta](https://hunterhub.com.br/blog/como-ser-ponto-de-coleta-mercado-livre/) e [Envios Flex](https://hunterhub.com.br/blog/mercado-envios-flex/); SellSync sobre [ganho do ponto](https://sellsync.ai/pt/blog/quanto-ganha-ponto-entrega-mercado-livre/) e [transportadora parceira](https://sellsync.ai/pt/blog/como-ser-transportadora-parceira-mercado-livre/); Ecommerce na Prática sobre [coleta](https://ecommercenapratica.com/blog/mercado-envios-coleta/); Vida de Motorista sobre [Envios Extra](https://vidademotorista.com.br/guia-mercado-envios-extra/); NoVolante, [vaga em São Carlos](https://api.novolante.com.br/Vaga/Detalhe/7879); Transporte Moderno sobre [Correios abaixo de 5%](https://transportemoderno.com.br/2026/08/21/mercado-livre-reduz-correios-a-menos-de-5-das-entregas/) e [72 centros](https://transportemoderno.com.br/2026/10/16/mercado-livre-preve-72-centros-logisticos-no-brasil/).
- **Shopee, guias e imprensa:** Hunter HUB sobre [Entrega Direta](https://hunterhub.com.br/blog/shopee-entrega-direta/); Tecnologística sobre a [rede em 2026](https://www.tecnologistica.com.br/noticias/estrutura/21698/shopee-aumenta-em-mais-de-60-numero-de-centros-de-distribuicao-no-brasil-em-2026/); Mundo Logística sobre [hubs no Paraná](https://mundologistica.com.br/noticias/shopee-inaugura-seis-hubs-logisticos-no-parana); São Carlos em Rede sobre [Ibitinga](https://saocarlosemrede.com.br/shopee-ibitinga/); Serasa sobre [ganho do entregador](https://www.serasa.com.br/renda-extra/quanto-ganha-entregador-shopee/).
- **Rotas e entrega local:** [Jornal Cruzeiro](https://www.jornalcruzeiro.com.br/tendencias/valor-que-mercado-livre-shopee-e-amazon-pagam-por-entrega-qual-vence/), [Guia de Economia Pessoal](https://guiadeeconomiapessoal.com.br/shopee-ou-mercado-livre-para-entregar-2026/), Click Petróleo e Gás sobre a [rota de R$ 550](https://clickpetroleoegas.com.br/r-550-por-dia-em-rota-de-fiorino-entregador-diz-que-fez-r-2-750-em-5-dias-abasteceu-3-vezes-gastou-r-800-de-diesel-e-mostra-os-r-1-950-que-ficaram-na-semana-antes-dos-outros-btl96/) e o [ponto Jadlog](https://clickpetroleoegas.com.br/lojista-que-abriu-uma-ferragem-ha-4-meses-vira-ponto-da-jadlog-e-recebe-devolucoes-da-shein-e-do-tiktok-shop-por-cerca-de-r-0-60-o-pacote-depois-de-a-shopee-nao-responder-btl96-mhbb01/), [Federal Flex](https://www.federalflex.com.br/), [Cargoos](https://cargoos.com.br/blog/envios-flex-mercado-livre), [EntregaPro](https://entregapro.com/oportunidades/agregar-fiorino).
- **Amazon e outras redes:** Mundo Logística sobre o [programa DSP](https://mundologistica.com.br/noticias/programa-de-logistica-da-amazon-auxilia-no-desenvolvimento-de-empreendedores-brasileiros) e os [Loggi Pontos](https://mundologistica.com.br/noticias/loggi-busca-pontos-parceiros-para-ampliar-conexao-logistica); Exame sobre o [Hub Delivery](https://exame.com/negocios/quer-ganhar-renda-extra-com-a-amazon-pequenos-negocios-se-tornam-canais-de-entregas-em-comunidades/); [Loggi](https://www.loggi.com/fazer-entregas/transportadoras-parceiras); [Correios](https://www.correios.com.br/parceria); [franquia Jadlog](https://franquias.portaldofranchising.com.br/franquia-jadlog/).
- **Cidades e mercado:** Caravela para [São Carlos](https://www.caravela.info/municipios/sp/sao-carlos-sp), [Pato Branco](https://www.caravela.info/municipios/pr/pato-branco-pr), [Araraquara](https://www.caravela.info/municipios/sp/araraquara-sp) e [Francisco Beltrão](https://www.caravela.info/municipios/pr/francisco-beltrao-pr); São Carlos em Rede sobre o [polo logístico](https://saocarlosemrede.com.br/centro-de-logistica-sao-carlos/) e o [centro do Mercado Livre](https://saocarlosemrede.com.br/centro-de-distribuicao-do-mercado-livre-se-instalara-em-sao-carlos/); Mercado&Consumo sobre a [previsão da Abiacom](https://mercadoeconsumo.com.br/16/02/2026/ecommerce/e-commerce-cresce-15-no-brasil-e-se-aproxima-de-r-260-bilhoes-em-2026/); Agência Gov sobre a [população do país](https://agenciagov.ebc.com.br/noticias/202508/populacao-estimada-do-pais-chega-a-213-4-milhoes-de-habitantes-em-2025).
- **Regras e custos:** ANTT sobre [requisitos do RNTRC](https://www.gov.br/antt/pt-br/assuntos/cargas/rntrc-1/requisitos) e o [FAQ antigo](http://appweb2.antt.gov.br/carga/rodoviario/faq.asp); [Resolução ANTT 5.982/2022](https://www.normasbrasil.com.br/norma/resolucao-5982-2022_433069.html); Mundo Logística sobre [seguros obrigatórios](https://mundologistica.com.br/noticias/regras-antt-seguros-obrigatorios-transporte-cargas-entram-em-vigor) e [IBS e CBS no Simples](https://mundologistica.com.br/noticias/transportadoras-simples-nacional-ibs-cbs); Portal Tributário sobre [transporte no Simples](https://www.portaltributario.com.br/guia/simples_transportes1.htm); SBT News sobre a [periculosidade](https://sbtnews.sbt.com.br/noticia/economia/motociclistas-com-carteira-assinada-passam-a-receber-adicional-de-periculosidade-a-partir-desta-sexta); AdvReview sobre o [Tema 1.291](https://advreview.com/blog/motorista-de-aplicativo-vinculo-emprego-stf); Meu Contador Online sobre [empresa de entregas](https://www.meucontadoronline.com.br/blog/abrir-empresa-de-entrega-para-o-mercado-livre/); Terra Brasil Notícias sobre os [preços da ANP](https://terrabrasilnoticias.com/2026/11/anp-aponta-preco-da-gasolina-em-r-647-e-etanol-a-r-429/).

Mapas conferidos pelo Wesley em 3 de dezembro de 2026, no navegador: [Agências Mercado Livre](https://envios.mercadolivre.com.br/shipping/agencies-map?flow=drop-off-places), [pontos dos Correios no CEP Certo](https://cepcerto.com/pontos-coleta) e [pontos Pegaki](https://locationsmap.pegaki.com.br).
