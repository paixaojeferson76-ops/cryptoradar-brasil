---
title: "Ethereum Foundation identifica novo vetor de ataque à criptografia de Bitcoin e Ethereum"
description: "Justin Drake revelou que pesquisadores da Ethereum Foundation encontraram um método avançado de ataque à criptografia de curva elíptica usada em redes cripto."
seoTitle: "Ataque à criptografia atinge Bitcoin e Ethereum, diz fundação"
seoDescription: "Pesquisadores da Ethereum Foundation identificaram vulnerabilidade na curva elíptica que protege o Bitcoin e o Ethereum."
pubDate: 2026-12-18T10:25:03-03:00
author: redacao
category: ethereum
tags: ["Ethereum", "Bitcoin", "criptografia", "segurança", "Ethereum Foundation"]
type: noticia
sources:
  - title: "Ethereum Foundation Found a 'Much More Devastating Attack' on Bitcoin's Cryptography"
    url: "https://decrypt.co/385298/ethereum-foundation-much-more-devastating-attack-cryptography-bitcoin"
    publisher: "Decrypt"
    accessed: 2026-12-18
  - title: "Ethereum Foundation researchers found a ‘much more devastating’ attack on elliptic curve cryptography, Justin Drake says"
    url: "https://theblock.co/news/ecosystems/2026-12-17-ethereum-foundation-researchers-found-a-much-more-devastating-attack-on-elliptic-curve-cryptography-justin-drake-says-455926"
    publisher: "The Block"
    accessed: 2026-12-18
draft: false
generatedBy: "gemini:gemini-3.8-flash"
reviewed: true
---
Pesquisadores da Ethereum Foundation identificaram um método de ataque "muito mais devastador" contra a criptografia de curva elíptica que protege as redes [Bitcoin](/noticias/o-que-e-bitcoin) e [Ethereum](/noticias/o-que-e-ethereum). A informação foi divulgada pelo pesquisador Justin Drake nesta quarta-feira (17) durante um seminário promovido pela Ethereum Institutional, conforme relataram os portais Decrypt e The Block.

Segundo Drake, um grupo composto por sete especialistas da organização está analisando a extensão das consequências antes de publicar as conclusões técnicas. O pesquisador não informou se a equipe obteve capacidade prática de recuperar chaves privadas de carteiras nem os custos computacionais envolvidos na operação.

## Avanços computacionais e impacto na curva secp256k1

A vulnerabilidade relatada supera um modelo formulado recentemente pelo matemático Kaiyi Zhang, da Universidade de Tsinghua, que utilizou o sistema de inteligência artificial GPT-6.3 Astra, da OpenAI, para atacar curvas elípticas em computadores convencionais. Pelas estimativas de Zhang, sua abordagem exigiria cerca de 8 milhões de vezes mais esforço computacional do que métodos preexistentes aplicados ao Bitcoin.

Contudo, Drake afirmou que as constantes matemáticas que balizam a capacidade de processamento necessária para o ataque estão sendo aprimoradas a cada hora. Tanto a rede do Bitcoin quanto a do Ethereum empregam o mesmo padrão criptográfico, denominado secp256k1, responsável por derivar chaves públicas a partir de chaves privadas. Caso o cálculo inverso seja viabilizado com custo acessível, agentes mal-intencionados poderiam assinar transações indevidamente.

Drake destacou a vulnerabilidade de instituições que custodiam mais de US$ 1 bilhão em carteiras com chaves públicas expostas. Ele afirmou que a fundação manteve contato com a corretora Binance, informando que a plataforma começou a adotar medidas operacionais defensivas chamadas de "modo bunker". Em carteiras convencionais de Ethereum, a chave pública não é revelada no ato de recebimento de ativos, mas apenas quando ocorre a assinatura de uma transação de saída.

## Prazos para o Tornado Cash e atualização na rede

Drake também reforçou os avisos direcionados aos usuários do serviço de privacidade Tornado Cash, recomendando que retiradas de fundos sejam efetuadas rapidamente, ao longo dos próximos dias. Dez dias antes, o pesquisador e seu colega Antonio Sanso haviam indicado uma janela de semanas para a remoção dos valores. O Tornado Cash adota uma curva elíptica distinta, a BN254, para validar depósitos de forma anônima, e Drake apontou que um ataque nesse protocolo poderia ter custo inferior ao montante depositado no misturador.

Drake ressaltou que não há motivo para pânico quanto a saldos mantidos em carteiras ordinárias de Ethereum, mas pontuou que o cenário exige atenção rigorosa. Toda a equipe da fundação foi direcionada para ações de transição técnica, em processo comparado pelo moderador do evento, Ben Chodroff, à magnitude da atualização The Merge, realizada em 2022.

A Ethereum Foundation estabeleceu como meta o primeiro trimestre de 2027 para a implementação da atualização Hegotá. De acordo com o diretor-executivo da Ethlabs, Ansgar Dietrichs, a proposta permitirá que os usuários adicionem chaves resistentes à computação quântica e revoguem credenciais antigas sem alterar seus endereços na rede.
