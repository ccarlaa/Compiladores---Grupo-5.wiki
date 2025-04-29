# Documentação do Analisador Léxico do Compilador de C para Português

## Introdução

O arquivo **lexer.l**, criado com **Flex**, busca identificar os principais elementos da linguagem **C** para possibilitar seu versionamento em **português**. Dessa forma, o analisador léxico apoia na criação dos **tokens** que serão usados por um **parser**, criado com o **Bison**. 

---

## Fluxo Definido - Analisador Léxico

1. Ignorar espaços e comentários.
2. Identificar números, strings e caracteres.
3. Reconhecer palavras-chave e operadores da linguagem.
4. Tratar identificadores.
5. Reportar erros em caracteres inválidos.
---

## Estrutura

### 1. Integração 

```c
#include "parser.tab.h"
```

O `parser.tab.h` é incluído para garantir que os tokens definidos sejam reconhecidos no lexer, evitando erros.

**Configurações do Flex**:
- `noyywrap`: elimina necessidade de função `yywrap`.
- `nounput`, `noinput`: evita sobrecarga de código desnecessário.
- `yylineno`: permite rastrear o número da linha automaticamente.

---

### 2. Definições Regulares

```c
DIGITO      [0-9]
LETRA       [a-zA-Z_]
ID          {LETRA}({LETRA}|{DIGITO})*
INTEIRO     {DIGITO}+
REAL        {DIGITO}+"."{DIGITO}+
ESPACO      [ \t\n\r]
```

Foram definidos padrões com expressões regulares nomeados para facilitar expansões e manutenções. 

---

### 3. Regras de Análise

#### 3.1 Ignorar Espaços e Comentários

```c
{ESPACO} { }
"//".* { }
"/*"([^*]|\*+[^*/])*\*+"/" { }
```

Como comentários e espaços não geram tokens, não os consideramos na análise sintática.

#### 3.2 Números

- **Inteiros** e **Reais**:

```c
{INTEIRO} { yylval.ival = atoi(yytext); return NUMERO; }
{REAL}    { yylval.fval = atof(yytext); return NUMERO; }
```

Foi decidido manter inteiros e reais com o mesmo token para simplificar o processo no momento atual.


#### 3.3 Palavras-chave

Exemplo:
```c
"int" { return TIPO_INTEIRO; }
"if"  { return SE; }
"else" { return SENAO; }
```

Cada palavra-chave do C foi traduzida diretamente para um token em português para padronizar a tradução e facilitar a análise sintática.

#### 3.4 Operadores

Exemplo:
```c
"+=" { return MAIS_IGUAL; }
"==" { return IGUAL_IGUAL; }
"&&" { return E_LOGICO; }
"{" { return ABRE_CHAVE; }
```

Também foram mapeados para tokens em português, respeitando a semântica do C.

#### 3.5 Identificadores

```c
{ID} { yylval.sval = strdup(yytext); return IDENTIFICADOR; }
```

Tudo que não for palavra-chave é mapeado como **identificador**, sendo copiado para o parser.

#### 3.6 Tratamento de Erros

```c
. { fprintf(stderr, "Caractere não reconhecido: %s\n", yytext); return -1; }
```

Report de caracteres inválidos para debug. 

---

## Conclusão

O analisador léxico do projeto foi desenvolvido de forma a reconhecer os principais elementos da linguagem C para possibilitar o funcionamento inicial do compilador. As palavras-chave da linguagem de programação foram traduzidas para o português e o código visa a expansibilidade e permite a adição de novos  tipos de dados necessários no decorrer do projeto. 



