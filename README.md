# Automação de cadastro de trabalhos (B)

App para Mac que copia trabalhos de um sistema e cadastra em outro. Ele lê os dados do pedido, preenche as instruções padrão, não duplica trabalhos que já existem e gera um relatório da rodada em PDF.

## Instalar ou atualizar

Requisitos: Mac com Apple Silicon (M1 ou mais novo) e macOS 12 ou mais novo.

Abra o **Terminal** e cole:

```bash
curl -fsSL https://raw.githubusercontent.com/Brutus05/Automacao-JMI-IA--releases/main/install.sh | bash
```

O instalador baixa a versão mais nova, instala em **Aplicativos** e abre o app. Para atualizar, rode o mesmo comando: as senhas memorizadas, as instruções e os relatórios são mantidos.

## Primeiro uso

1. Faça login nos dois sistemas dentro do app. O app pergunta se quer memorizar a senha, que fica no Chaveiro do macOS.
2. Rode primeiro no **Modo teste**: ele preenche o formulário, mas não salva nada. Trabalhos que já existem no sistema de destino não são preenchidos e aparecem no relatório com o motivo.
3. Quando estiver tudo certo, use o **Modo autônomo**.

O botão **Relatórios** no app abre a pasta em que eles ficam.

## Desinstalar

1. Feche o app e arraste o ícone dele, em **Aplicativos**, para o Lixo.
2. Para apagar também senhas, instruções e relatórios, abra no Finder a pasta `~/Library/Application Support` e apague só a pasta que tem o mesmo nome do app.
