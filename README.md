# OfficeSupply Online - Product Page Variant

Versão variante da página de produto desenvolvida para um teste A/B com foco em aumentar a conversão de produtos de alta margem da OfficeSupply Online.

## Sobre o Projeto

Esta aplicação representa a versão B do experimento. Em testes A/B, a variante é a versão modificada de uma página criada para validar se determinadas alterações geram melhor desempenho do que a versão original.

O objetivo desta implementação é aumentar a percepção de valor do produto e estimular a decisão de compra por meio de melhorias visuais e estratégicas na interface.

## Hipótese do Experimento

A hipótese testada neste projeto é que a inclusão de elementos de destaque, prova social e incentivo à compra pode aumentar a taxa de conversão da página de produto em relação à versão controle.

## Alterações da Versão Variant

A versão B foi desenvolvida com mudanças específicas para reforçar confiança, urgência e clareza na decisão de compra:

- Selo de destaque para evidenciar o produto na categoria
- Mensagem de prova social para reforçar a aceitação entre clientes
- Seção com benefícios principais do produto
- Aviso de escassez com informação de disponibilidade limitada
- Botão de ação alterado de `Adicionar ao Carrinho` para `Comprar Agora`

## Objetivo da Variante

A proposta desta versão é validar se uma página com comunicação mais persuasiva e foco em conversão gera resultados superiores aos da interface original.

## Estrutura Avaliada no Teste

O experimento considera a comparação entre duas versões da página:

- **Versão A:** página original, sem alterações
- **Versão B:** página otimizada com elementos de conversão

A divisão de tráfego prevista para o teste é de 50% para cada versão, prática comum em testes A/B para permitir uma comparação equilibrada entre as variações.

## Métricas Monitoradas

### KPI principal

- Taxa de conversão

### Métricas secundárias

- Taxa de cliques no botão de compra
- Taxa de adição ao carrinho
- Receita por visitante
- Tempo médio de permanência na página
- Taxa de rejeição

## Ferramentas de Monitoramento

As ferramentas previstas para acompanhamento do experimento são:

- Optimizely
- Google Analytics 4
- Microsoft Clarity
- Dashboards internos de Business Intelligence

## Critério de Sucesso

A variante será considerada vencedora caso apresente melhora nos indicadores definidos e alcance 95% de confiança estatística, reduzindo a probabilidade de que o resultado tenha ocorrido por acaso.

## Acesso ao Projeto

Deploy da versão variant:

[https://product-page-variant.vercel.app/](https://product-page-variant.vercel.app/)

## Como Executar Localmente

```bash
git clone <url-do-repositorio>
cd <nome-do-projeto>
npm install
npm run dev
```

Depois disso, abra o navegador e acesse a rota da aplicação local.

## Tecnologias Utilizadas

- HTML
- CSS
- Vercel para deploy

## Contexto Acadêmico

Este projeto foi desenvolvido como parte de uma proposta de teste A/B aplicada ao cenário de e-commerce, com foco em otimização de conversão para produtos com alta margem de contribuição.

## Próximos Passos

Caso a variante apresente desempenho superior, o experimento pode ser expandido para testar novos elementos, como:

- Avaliações de clientes
- Frete grátis
- Selos de segurança
- Variações de layout
- Diferentes copies promocionais

## Licença

Este projeto é destinado a fins acadêmicos e de estudo.
