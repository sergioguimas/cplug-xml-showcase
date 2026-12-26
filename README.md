# CPlug XML

**Coleta mensal de documentos fiscais por filial** · 2026 · Projeto individual de [Sérgio Guimarães](https://github.com/sergioguimas)

No fechamento do mês, a equipe fiscal precisa baixar os XMLs de cada filial. O portal pode demorar para gerar o pacote e mantém os links de exportações anteriores. Como saber se o ZIP disponível é o que acabou de ser solicitado?

Desenvolvi uma automação que registra os links já existentes antes de pedir a exportação. Quando o novo arquivo aparece, o serviço baixa o ZIP e organiza os XMLs por filial e categoria.

- **Aplicação** · Rotina fiscal de uma empresa com várias filiais. Identidade preservada.
- **Situação** · Automação implementada em repositório privado. Demonstração local com dados fictícios.
- **Tecnologias** · JavaScript, Node.js, Playwright, Chromium e unzipper.

[Coleta por filial](#coleta-por-filial) · [Retomada](#retomada) · [Validação](#validação)

## Coleta por filial

No exemplo de novembro, as filiais Centro e Jardim têm documentos com os mesmos nomes. O serviço mantém um registro de solicitação por identificador de empresa. Cada filial recebe uma pasta própria, com três arquivos neste exemplo.

![Saída da simulação com dois pedidos, dois arquivos ZIP e três XMLs por filial](telas/coleta.png)

Dentro do ZIP, um documento enviado e outro recebido também podem ter nomes iguais. O prefixo da categoria permite distinguir os dois na pasta de destino.

```text
xml/
├── Centro/
│   ├── enviadas__001.xml
│   ├── enviadas__002.xml
│   └── recebidas__001.xml
└── Jardim/
    ├── enviadas__001.xml
    ├── enviadas__002.xml
    └── recebidas__001.xml
```

## Retomada

O que acontece ao repetir a coleta da filial Centro? O serviço reencontra a solicitação pelo período, pela empresa e pelo destinatário. Com o ZIP e a pasta de saída preservados, ele reaproveita os arquivos locais.

![Ao retomar a coleta do Centro, o serviço encontra o ZIP e os três XMLs já existentes](telas/retomada.png)

| Medida da simulação | Primeira coleta das duas filiais | Retomada do Centro |
|---|---:|---:|
| Novas solicitações | 2 | 0 |
| Downloads | 2 | 0 |
| Novos XMLs extraídos | 6 | 0 |

A retomada acima exercita o serviço de uma filial. Ao iniciar a rotina completa pela linha de comando, o programa recria a pasta de saída e pode extrair os XMLs novamente a partir dos ZIPs locais.

## Decisões técnicas

| Situação | Comportamento da automação |
|---|---|
| O histórico mostra um ZIP antigo do mesmo período | Compara os links com os registrados antes do pedido e aguarda um novo. |
| A empresa fez uma exportação parcial durante o mês | No fechamento automático, solicita o período completo. |
| Uma filial está indisponível | Registra a situação e continua com as demais. |
| O portal demora a concluir o pedido | Limita a espera e preserva o estado para uma nova consulta. |

## Validação

Em 26 de dezembro de 2026, **16 testes automatizados passaram**. Eles cobrem o calendário, o histórico de exportações, o estado por empresa, as regras de retomada e o tratamento de nomes e caminhos de arquivos.

A demonstração executou o serviço original com portal e downloads simulados. Um leitor ZIP de teste substituiu a biblioteca de produção. As imagens reproduzem a saída dessa execução, com os horários omitidos. A navegação no portal real ficou fora da validação.

---

[Perfil de Sérgio Guimarães](https://github.com/sergioguimas) · [Histórico desta apresentação](CHANGELOG.md)
