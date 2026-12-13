# Itaú PIX — pagamento Pix com QR Code

Módulo de pagamento instantâneo Pix pelo Banco Itaú, com QR Code e código copia-e-cola.

| Campo | Valor |
| --- | --- |
| Módulo | `HEX_ItauPix` |
| Versão | 1.0.0 |
| Método de pagamento | `itaupix` |
| Banco/Adquirente | Banco Itaú (SDK `hex/api-itau`) |
| Compatibilidade | Magento_Checkout, Magento_Store, Magento_Catalog |
| PHP | ≥ 7.4 |
| Licença | Comercial — ver LICENSE.txt |

## O que o módulo faz

- Gera cobrança Pix pela API do Itaú, usando o SDK `hex/api-itau`.
- Produz o QR Code e o código copia-e-cola; o QR Code é gerado com `endroid/qr-code`.
- Classe de pagamento `HEX\ItauPix\Model\Payment\Pix`.
- Título no checkout: "Pagar com PIX - Banco Itaú".
- Habilitado por padrão (`active` = 1).
- Cria tabela própria no banco via `db_schema`.

## Como o pagamento é confirmado

A confirmação é assíncrona, por tarefa de cron a cada minuto (expressão `* * * * *`). O cron consulta o status da cobrança junto ao Itaú e, quando o Pix é recebido, emite a invoice automaticamente no pedido.

## Requisitos

- PHP ≥ 7.4.
- Dependências Composer: `endroid/qr-code ^4.6` e `hex/api-itau@dev`.
- Módulos Magento: Magento_Checkout, Magento_Store, Magento_Catalog.

## Instalação

O código é entregue em pacote ZIP e copiado para `app/code/HEX/ItauPix/`. Depois, na raiz do Magento:

```bash
bin/magento module:enable HEX_ItauPix
bin/magento setup:upgrade
bin/magento setup:di:compile
bin/magento cache:flush
```

## Configuração

Caminho no admin: Lojas → Configuração → Sales → Payment Methods → grupo "Itaú PIX - HEX Ecommerce".

| Campo no admin | O que é | Obrigatório? |
| --- | --- | --- |
| Enabled | Liga ou desliga o método de pagamento | Não |
| Title | Título exibido no checkout | Não |
| Client_id | Identificador do cliente na API do Itaú | Sim |
| Client_secret | Segredo do cliente na API do Itaú | Sim |
| Chave PIX | Chave Pix que recebe o pagamento | Sim |
| Arquivo KEY | Chave privada usada no mTLS | Não |
| Arquivo CRT | Certificado público usado no mTLS | Não |
| Deadline for payment | Prazo para o pagamento | Não |
| Applicable Countries | Países em que o método aparece | Não |
| Specific Countries | Países específicos, quando a aplicação é restrita | Não |
| Sort Order | Ordem de exibição entre os métodos | Não |

## Estorno e cancelamento

O módulo não implementa estorno. A devolução do Pix é feita manualmente no banco ou no PSP, e o reflexo no pedido precisa ser feito à mão no Magento. Não há reversão automática.

## Solução de problemas

- **Pix gerado não confirma o pedido** → o cron de minuto não está rodando ou está falhando → verificar se o cron do Magento está ativo e se a tarefa de atualização de status está na agenda.
- **Erro de autenticação no Itaú** → `Client_id` ou `Client_secret` inválidos → conferir as credenciais no grupo de configuração do Itaú PIX.
- **Erro de mTLS na comunicação** → arquivo KEY ou CRT ausente ou inválido → conferir os campos "Arquivo KEY" e "Arquivo CRT".
- **QR Code não é exibido no checkout** → dependência `endroid/qr-code` não instalada ou chave Pix ausente → rodar `composer install` e conferir o campo "Chave PIX".
- **Método não aparece no checkout** → `active` está em 0 → habilitar o método no admin.

## Licença e suporte

Uso comercial proprietário; o texto da licença está em LICENSE.txt. Suporte: contato@hexcommerce.com.br.
