# Sistema de Despesas Corporativas

Projeto Integrador do curso de Gestão da Tecnologia da Informação – UNISA.

O programa foi desenvolvido em Python para registrar e consultar despesas realizadas por funcionários durante viagens corporativas.

## Funcionalidades

- Cadastro de despesas com geração automática de código.
- Validação de campos obrigatórios, data e valor.
- Listagem das despesas cadastradas.
- Consulta de uma despesa pelo código.
- Relatório com quantidade de despesas, valor total, média, maior e menor despesa e total por funcionário.
- Armazenamento dos registros em arquivo CSV.

## Arquivos

- `sistema.py`: código-fonte do programa.
- `despesas.csv`: arquivo de dados criado ou atualizado automaticamente pelo sistema.
- `sistema.exe`: versão executável para Windows, disponibilizada na área de artefatos do GitHub Actions após a compilação.

## Executar usando Python

1. Instale o Python 3 no Windows.
2. Baixe o arquivo `sistema.py` deste repositório.
3. Abra a pasta onde o arquivo foi salvo.
4. Na barra de endereço do Explorador de Arquivos, digite `cmd` e pressione Enter.
5. Execute:

```bash
python sistema.py
```

Se o comando `python` não funcionar, tente:

```bash
py sistema.py
```

O arquivo `despesas.csv` será criado na pasta de execução após o primeiro cadastro. Mantenha o arquivo CSV junto ao programa para que os registros continuem disponíveis nas próximas execuções.

## Executar a versão .EXE

1. Baixe `sistema.exe` nos artefatos da execução mais recente do workflow **Gerar executável Windows**, na aba **Actions** deste repositório.
2. Extraia o arquivo, caso tenha baixado o artefato compactado.
3. Coloque `sistema.exe` em uma pasta na qual o usuário tenha permissão para gravar arquivos.
4. Execute `sistema.exe` com dois cliques.

O programa abrirá em uma janela de terminal. O arquivo `despesas.csv` será criado na pasta de execução após o primeiro cadastro. Para manter os registros, não apague nem mova esse CSV entre as execuções.

## Gerar o executável

O executável é compilado no Windows por meio do GitHub Actions e do PyInstaller. Para gerar uma nova versão, envie uma alteração para a branch `main` ou execute manualmente o workflow **Gerar executável Windows** na aba **Actions**.

## Observação

Este sistema é um protótipo acadêmico para demonstração de conceitos introdutórios de programação. Ele registra e apresenta informações de despesas, mas não realiza aprovação nem pagamento de reembolsos.
