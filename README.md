[README_atualizado.md](https://github.com/user-attachments/files/35630653/README_atualizado.md)
# Sistema de Reembolso Corporativo

Sistema simples para registrar e consultar despesas de viagens corporativas, desenvolvido em Python como Projeto Integrador do curso de Gestão de TI da UNISA.

## Funcionalidades

- Cadastro de despesas e identificação por código.
- Consulta e listagem de despesas.
- Relatórios com totais, média, maior e menor despesa e valores por funcionário.
- Armazenamento dos registros em arquivo CSV.

## Como baixar e executar

É possível utilizar o programa sem instalar Python, por meio do executável para Windows.

1. Acesse a página do projeto: [Sistema de Reembolso Corporativo](https://github.com/carlosvieira0123-beep/Sistema_despesa_corporativa).
2. Abra a seção **Releases**, localizada na página do repositório.
3. Entre na versão mais recente.
4. Na área de arquivos da versão (*Assets*), clique em **sistema.exe** para baixar.
5. Após o download, execute o arquivo `sistema.exe`.

O programa será aberto no terminal do Windows.

**Importante:** mantenha o arquivo `despesas.csv` na mesma pasta do executável, quando ele já existir. Esse arquivo armazena os registros cadastrados. Não o apague se quiser preservar os dados.

Se o Windows exibir um aviso de segurança ao abrir o executável, confirme que o arquivo foi baixado da seção **Releases** deste repositório antes de prosseguir.

## Executar pelo código-fonte

Também é possível executar o projeto com Python instalado:

```bash
python sistema.py
```

## Arquivos do projeto

- `sistema.py` — código-fonte do sistema.
- `despesas.csv` — arquivo utilizado para armazenar as despesas cadastradas.
- `sistema.exe` — versão executável para Windows, disponível na seção **Releases**.

## Finalidade acadêmica

Projeto desenvolvido para fins acadêmicos. O sistema é um protótipo de registro e consulta de despesas e não realiza aprovação ou pagamento de reembolsos.
