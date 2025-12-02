# Analisador Léxico em Python

Este projeto implementa um **analisador léxico** em Python para uma linguagem inspirada em C/Java, com suporte a palavras reservadas, identificadores, números, operadores, símbolos e tratamento detalhado de erros léxicos.

O código foi desenvolvido para ser executado tanto em **Google Colab** quanto **localmente** em ambiente Python.

---

## 🎯 Objetivo

O analisador léxico tem como propósito:

- Ler um arquivo de entrada contendo código fonte.
- Reconhecer e listar os **tokens válidos**, como:
  - palavras reservadas  
  - identificadores  
  - constantes inteiras e reais  
  - constantes de caractere e strings  
  - operadores aritméticos, lógicos e relacionais  
  - delimitadores como parênteses, colchetes, chaves, vírgulas, ponto e vírgula, etc.
- Detectar e exibir **erros léxicos** com linha, coluna e descrição, por exemplo:
  - números malformados  
  - identificadores iniciados com dígito  
  - caracteres não terminados, vazios ou com escape inválido  
  - strings não terminadas  
  - comentários de bloco não terminados ou aninhados  
  - operadores lógicos malformados  
  - símbolos inválidos

---

## 🧱 Estrutura do Código

O código principal é organizado em:

- **Constantes globais**
  - `PALAVRAS_RESERVADAS`: `int`, `float`, `char`, `boolean`, `void`, `if`, `else`, `for`, `while`, `scanf`, `println`, `printf`, `return`, `public`, `private`, `main`.
  - `SIMBOLOS_SIMPLES`: parênteses, chaves, colchetes, vírgula, ponto e vírgula, ponto.

- **Classe `Token`**
  - Representa um token com:
    - tipo
    - lexema
    - linha
    - coluna

- **Classe `Scanner`**
  - Responsável por percorrer o código fonte e gerar:
    - lista de `tokens`
    - lista de `erros`
  - Métodos principais:
    - `scan_identifier_or_keyword`
    - `scan_number`
    - `scan_char_constant`
    - `scan_string_constant`
    - `scan_comment`
    - `scan_relational_op`
    - `scan_op_arit_logico`
    - `scan_tokens` (loop principal)

- **Função `main(arquivo_fonte_path)`**
  - Lê o arquivo de código fonte.
  - Executa o scanner.
  - Imprime:
    - lista de tokens **ou**
    - lista de erros léxicos encontrados.

O arquivo de entrada padrão no código é:

```python
caminho_arquivo = "scanner_test_input_with_errors.txt"


link do projeto: - **Link do colab: https://colab.research.google.com/drive/1m4b4UsH70BKLfROFFSm5ak-fNV_Yl-pz?usp=sharing**
