# Plano de validação: 30 dias, sem programar

> Objetivo: descobrir com **evidência**, e não com opinião, se a ideia funciona antes de investir em tecnologia. Este plano complementa a [estruturação da ideia](README.md).

## As quatro perguntas que precisam de resposta

1. **Demanda:** o público tem esse problema com frequência suficiente?
2. **Valor:** a nossa curadoria com execução é claramente melhor do que o que eles já usam?
3. **Negócio:** eles pagam, voltam e indicam?
4. **Oferta:** hotéis, restaurantes e experiências topam dar benefícios ou comissão?

---

## Semana 1: conversar e montar o acervo

- **10 a 15 entrevistas** com pessoas do público (roteiro abaixo).
- **5 conversas** com estabelecimentos: hotéis, restaurantes, experiências e transporte.
- **Acervo inicial:** 100 a 150 lugares de São Paulo numa planilha (campos abaixo). Comece pelo que você conhece de verdade. O resto, confira pessoalmente ou com alguém de confiança.

## Semanas 2 a 4: o concierge feito à mão, pelo WhatsApp

**A oferta:** *"Me diga quando você vem a São Paulo, e eu monto e reservo o seu dia perfeito."*

**O processo, que simula à mão o app do futuro:**

1. O cliente pede pelo WhatsApp e você faz 3 a 5 perguntas de perfil.
2. A IA gera um rascunho a partir da sua planilha (prompt abaixo).
3. Você revisa, ajusta e envia a proposta.
4. O cliente aprova, e você faz as reservas e confirma tudo.
5. No dia, você acompanha e resolve os imprevistos.
6. No dia seguinte, você pede uma avaliação rápida.

**Regras:**

- **Cobre algo desde o início:** um valor de teste por dia planejado (ex.: R$ 300 a 500) ou a pré-venda de "membro fundador". Dizer "eu usaria" não valida nada; pagar, sim.
- **Anote tudo:** quanto tempo levou cada roteiro, o que o cliente trocou, o que encantou e o que deu errado.
- **Ainda não automatize nada.** O objetivo agora é aprender, não crescer.

---

## Roteiro de entrevista com clientes

Pergunte sobre a vida da pessoa e sobre situações reais que já aconteceram, e não sobre a sua ideia.

1. Me conta da última viagem que você fez, a trabalho ou a lazer. Como escolheu o hotel? E os restaurantes?
2. Quem planejou? Você, um assistente, uma agência, o concierge do cartão ou do banco?
3. O que deu trabalho ou deu errado?
4. Lembra de um dia de viagem que foi perfeito? O que fez ele ser perfeito?
5. Já usou o concierge do cartão ou do banco? Como foi? Por que você usa (ou não usa) mais?
6. Quanto tempo você (ou alguém por você) gasta organizando isso?
7. Já pagou alguém para planejar uma viagem ou uma ocasião especial? Quanto?
8. Quando é a sua próxima viagem ou ocasião especial? → *ofereça o serviço aqui*
9. Quem mais você conhece que passa por isso? → *teste de indicação*

**Não pergunte "você usaria um app assim?".** Por educação, quase todo mundo diz que sim. O teste real é a pergunta 8: se a pessoa aceita o serviço e paga por ele.

## Roteiro de conversa com estabelecimentos

1. Como chegam hoje os seus melhores clientes?
2. Vocês trabalham com concierges ou agências? Pagam comissão? Quanto?
3. O que fariam por um cliente indicado por nós (upgrade, mesa garantida, cortesia)?
4. Que dias e horários vocês gostariam de preencher melhor?
5. O que faria vocês confiarem num parceiro novo?

---

## Métricas e metas para seguir em frente

| Métrica | O que mostra | Meta |
|---|---|---|
| Dias perfeitos executados | Se você consegue entregar | 20 ou mais |
| Itens do roteiro aceitos sem troca | A qualidade da curadoria | 70% ou mais |
| Clientes que pagaram | Se há disposição a pagar | Pelo menos 1 em cada 3 |
| Clientes que pediram ou marcaram um segundo dia | Se o valor é real | 40% ou mais |
| Clientes que indicaram alguém sem você pedir | O valor percebido e o canal de crescimento | 30% ou mais |
| Horas de trabalho por roteiro | Custo e capacidade de crescer | Medir e acompanhar a queda |
| Estabelecimentos com benefício ou comissão | Se a oferta topa participar | 5 ou mais |

**Como ler o resultado:**

- **Recompra e indicação altas:** a ideia está validada. Siga para o MVP digital.
- **Muitos elogios e pouca recompra:** o produto encanta, mas não faz falta. Reveja o público ou a proposta.
- **Recompra alta, mas ninguém paga:** o valor existe, mas quem paga é outro. Teste a venda para empresas (bancos, empresas, assistentes).
- **Os clientes gostam, mas os estabelecimentos não topam:** o modelo depende de taxa ou assinatura, e não de comissão.

---

## Campos da planilha do acervo

| Campo | Exemplo |
|---|---|
| Nome, categoria, bairro | Restaurante · Jardins |
| Para quem é e para quem não é | Casais e conversas de negócio; não para crianças |
| Melhor mesa, quarto ou horário | Mesa junto à janela; chegar às 20h |
| Ambiente | Silencioso, luz baixa, traje esporte fino |
| Privacidade e segurança | Entrada discreta, manobrista, segurança na porta |
| Como reservar | Nome do contato, WhatsApp, antecedência necessária |
| Faixa de preço | $$$$ |
| Benefício negociado | Sobremesa de cortesia, upgrade |
| Dica de quem conhece | Prato fora do cardápio, qual sommelier procurar |
| Última verificação | Data. A curadoria envelhece: revise a cada 3 meses |

---

## Prompt de apoio para montar os roteiros (fase 0)

Cole num assistente de IA (ex.: Claude) junto com a planilha:

```text
Você é o concierge-chefe de um serviço de alto padrão em São Paulo.
Monte o dia perfeito para o cliente abaixo usando SOMENTE os lugares do acervo anexo.
Se faltar algo no acervo, diga o que falta em vez de inventar.

CLIENTE: [gostos, restrições, com quem está, estilo, faixa de gasto]
PEDIDO: [datas, horários livres, compromissos fixos, objetivo da viagem]

REGRAS
- Uma escolha principal por momento do dia, com uma frase explicando por que
  ela é certa para ESTE cliente, e uma alternativa.
- Respeite o horário de funcionamento, o tempo de deslocamento e o trânsito do horário.
- Para cada item: horário, endereço, como chegar, traje, o que reservar e com
  quanta antecedência.
- Tom discreto e preciso, sem exageros.

FORMATO: linha do tempo do dia; depois, a lista de reservas a fazer.

ACERVO: [colar a planilha]
```

Sempre revise antes de enviar: a IA erra horários e pode exagerar. A revisão humana faz parte do serviço.

## Exemplo de mensagem para o cliente

```text
Sexta, 12/03: seu dia em São Paulo

14h00  Fim da reunião na Faria Lima. Motorista esperando na saída.
14h30  Check-in antecipado no hotel (confirmado).
15h30  Visita privativa ao museu, com guia, por 1 hora.
18h00  Drinque no rooftop, mesa na varanda para o pôr do sol.
20h00  Jantar: menu-degustação vegetariano, combinado com a cozinha.
22h30  Jazz ao vivo, mesa reservada.

Está tudo confirmado. Para qualquer mudança, é só me chamar aqui.
```
