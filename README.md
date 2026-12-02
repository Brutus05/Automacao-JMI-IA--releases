# Automação JMI (BlueSkyVue) → InspectorADE

App para Mac que cadastra no InspectorADE os trabalhos do Dashboard da JMI no BlueSkyVue. Ele copia os dados do pedido, preenche as instruções padrão, não duplica trabalhos que já existem e gera um relatório da rodada em PDF.

## Instalar ou atualizar

Requisitos: Mac com Apple Silicon (M1 ou mais novo) e macOS 12 ou mais novo.

Abra o **Terminal** e cole:

```bash
curl -fsSL https://raw.githubusercontent.com/Brutus05/Automacao-JMI-IA--releases/main/install.sh | bash
```

O instalador baixa a versão mais nova, instala em **Aplicativos** e abre o app. Para atualizar, rode o mesmo comando: as senhas memorizadas, as instruções e os relatórios são mantidos.

## Primeiro uso

1. Faça login no BlueSkyVue e no InspectorADE dentro do app. O app pergunta se quer memorizar a senha, que fica no Chaveiro do macOS.
2. Rode primeiro no **Modo teste**: ele preenche o formulário, mas não salva nada. Trabalhos que já existem no InspectorADE não são preenchidos e aparecem no relatório com o motivo.
3. Quando estiver tudo certo, use o **Modo autônomo**.

Os relatórios ficam em `~/Library/Application Support/Automacao JMI/Relatorios`. O botão **Relatórios** no app abre essa pasta.

## Desinstalar

```bash
rm -rf "/Applications/Automacao JMI.app" "$HOME/Applications/Automacao JMI.app"
# para apagar também senhas, instruções e relatórios:
rm -rf "$HOME/Library/Application Support/Automacao JMI"
```
