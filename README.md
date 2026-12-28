# FinControl

Aplicativo pessoal de controle financeiro em um único arquivo HTML. O sistema funciona offline, não exige instalação de dependências e mantém os dados no `localStorage` do navegador.

## Características

- Dashboard financeiro com saldos, patrimônio, receitas, despesas e indicadores.
- Cadastro de contas, receitas, despesas, transferências e investimentos.
- Controle de orçamentos, dívidas, metas e lançamentos recorrentes.
- Relatórios financeiros com exportação para CSV.
- Backup manual e restauração por arquivo JSON.
- Conversor de moedas integrado.
- Tema claro e escuro.
- Busca global nos registros.
- Tela de lançamentos com visualização padrão de todos os registros, incluindo lançamentos futuros, e edição de receitas, despesas e transferências.
- Busca textual nos lançamentos por descrição, categoria, observações e tags.
- Filtros por status e moeda, ordenação por data e exportação CSV da lista filtrada.
- Ações rápidas para marcar receita como recebida ou despesa como paga.
- Duplicação segura de receitas e despesas como lançamentos previstos.
- Desfazer exclusão do último lançamento removido.
- Atalho `Ctrl+K`/`Cmd+K` para acessar a busca global.
- Diagnóstico de integridade e testes automáticos do motor financeiro.
- Interface responsiva para computador, tablet e celular.

## Moedas suportadas

O sistema permite registrar valores em três moedas:

| Código | Moeda | Uso |
|---|---|---|
| EUR | Euro | Moeda-base dos principais relatórios consolidados |
| BRL | Real brasileiro | Contas, lançamentos, investimentos e conversões |
| USD | Dólar americano | Contas, lançamentos, investimentos e conversões |

As conversões utilizam o euro como referência:

- `1 EUR = X BRL`
- `1 EUR = X USD`

As cotações são informadas manualmente em **Configurações → Taxa de câmbio**. Cada moeda possui sua própria data de cotação e histórico.

Os valores iniciais são apenas referências configuráveis:

- EUR/BRL: `6,20`
- EUR/USD: `1,08`

Atualize essas taxas antes de usar os valores consolidados para análise financeira.

## Como executar

Não é necessário instalar Node.js, banco de dados ou qualquer biblioteca externa.

### Opção 1: abrir diretamente

Abra o arquivo `index.html` em um navegador moderno.

### Opção 2: usar um servidor local

Um servidor local evita algumas restrições de segurança dos navegadores ao abrir arquivos diretamente:

```bash
python3 -m http.server 8000
```

Depois, acesse:

```text
http://localhost:8000
```

O aplicativo também pode ser hospedado em qualquer serviço de arquivos estáticos. O armazenamento continuará sendo local ao navegador usado para acessar a aplicação.

## Armazenamento dos dados

Os registros são salvos localmente na chave:

```text
fincontrol.state.v2
```

O sistema utiliza `localStorage` e não envia dados para servidores. Por isso, os registros ficam associados à combinação de navegador, dispositivo e origem da página.

Os dados não aparecem automaticamente em outro computador ou celular. Para transferi-los, use o fluxo de backup e restauração:

1. Abra **Configurações**.
2. Selecione **Exportar backup JSON**.
3. Guarde o arquivo em um local seguro.
4. Abra o projeto no outro dispositivo.
5. Selecione **Importar backup JSON**.
6. Escolha o arquivo exportado e confirme a substituição dos dados atuais.

A importação substitui todos os dados existentes no navegador de destino. Faça um novo backup antes de importar sobre uma instalação que já contenha registros.

## Estrutura financeira

Os valores monetários são armazenados em centavos inteiros. Por exemplo:

```text
€ 125,40 → 12540
```

Esse formato reduz erros de arredondamento em somas, parcelas, saldos e conversões.

Cada registro pode manter sua própria moeda, data, cotação, conta relacionada, status e observações. O sistema separa lançamentos previstos dos efetivamente recebidos ou pagos.

As transferências internas não são contabilizadas como receita ou despesa. Elas movimentam o saldo entre contas. Tarifas e IOF são debitados da conta de origem quando informados.

## Backup e segurança

O backup JSON contém o estado completo do aplicativo, incluindo:

- Contas.
- Receitas e despesas.
- Transferências.
- Investimentos e operações.
- Orçamentos.
- Dívidas e pagamentos.
- Metas.
- Recorrências.
- Configurações e históricos de cotação.

O `localStorage` não é criptografado. Qualquer pessoa com acesso ao perfil do navegador ou ao dispositivo pode potencialmente ler os registros.

Recomendações:

- Proteja o dispositivo com senha ou biometria.
- Armazene os backups em local protegido.
- Não envie o backup JSON para serviços públicos.
- Faça backups periódicos antes de apagar dados, trocar de navegador ou limpar o armazenamento.
- Não use o aplicativo em computador compartilhado sem limpar os dados ao final.

## Diagnóstico e testes

A área **Diagnóstico** informa:

- Problemas de integridade nos registros.
- Moedas desconhecidas.
- Registros órfãos ou duplicados, quando identificados.
- Tamanho aproximado do armazenamento.
- Última atualização salva.

A mesma área permite executar os testes automáticos do motor financeiro. Os testes cobrem conversões, saldos, receitas, despesas, transferências, investimentos, dívidas, recorrências, parcelamentos, orçamentos, projeções e migração de dados.

## Compatibilidade e migração

O schema atual é a versão 3. Dados antigos são normalizados automaticamente ao carregar o aplicativo.

A migração preserva os registros existentes em EUR e BRL e acrescenta o suporte a USD. Moedas inválidas encontradas em dados importados são convertidas para EUR durante a normalização.

## Limitações atuais

- Não existe sincronização automática entre dispositivos.
- Não há login ou perfis de usuário.
- Não há banco de dados remoto.
- As cotações não são buscadas automaticamente na internet.
- O armazenamento depende do limite definido pelo navegador.
- A limpeza dos dados do site pode apagar os registros locais.
- O histórico de cotações depende de atualização manual.

## Arquivos do projeto

```text
index.html   Aplicativo completo, com HTML, CSS e JavaScript.
README.md    Documentação do projeto.
```

O projeto foi desenvolvido como um aplicativo independente em arquivo único para facilitar cópia, backup e execução local.

## Licença

Nenhuma licença específica foi definida neste projeto. Adicione uma licença ao repositório caso o código seja distribuído ou reutilizado por terceiros.
