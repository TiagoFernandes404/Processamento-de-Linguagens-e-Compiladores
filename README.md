# 🔧 Compilador Pascal → VM — PLC 2024/25

> Trabalho prático de **Processamento de Linguagens e Compiladores** · LCC · Universidade do Minho · 2024/25

Compilador de um subconjunto de Pascal para uma máquina virtual (VM) de stack, implementado em Python com PLY (Python Lex-Yacc). Inclui análise léxica, sintática, semântica e geração de código.

---

## 🏗️ Pipeline do Compilador

```
Código Pascal (.pas)
        │
        ▼
  ┌─────────────┐
  │   Lexer     │  lexer.py   — tokenização (PLY lex)
  └──────┬──────┘
         │ tokens
         ▼
  ┌─────────────┐
  │   Parser    │  parser.py  — análise sintática + construção da AST (PLY yacc)
  └──────┬──────┘
         │ AST
         ▼
  ┌─────────────┐
  │   Sema      │  sema.py    — análise semântica e verificação de tipos
  └──────┬──────┘
         │ AST anotada
         ▼
  ┌─────────────┐
  │   CodeGen   │  codegen_vm.py — geração de instruções VM
  └──────┬──────┘
         │
         ▼
  Código VM (.vm)
```

---

## 📁 Estrutura

```
plc-compilador/
├── src/
│   ├── main.py         ← Ponto de entrada (CLI)
│   ├── lexer.py        ← Análise léxica (PLY lex)
│   ├── parser.py       ← Análise sintática + AST (PLY yacc)
│   ├── ast.py          ← Definição dos nós da AST
│   ├── sema.py         ← Análise semântica
│   └── codegen_vm.py   ← Geração de código VM
├── tests/              ← Programas Pascal de teste (.pas)
├── examples/           ← Output VM gerado (.vm)
├── docs/
│   ├── PLC.pdf             ← Relatório final
│   ├── projeto.pdf         ← Enunciado
│   └── VMdocumentation.txt ← Documentação da VM
└── .gitignore
```

---

## ▶️ Como Usar

**Pré-requisito:** Python ≥ 3.10

```bash
# Instalar dependências
pip install ply

# Compilar um ficheiro Pascal
python -m src.main tests/fatorial.pas -o output.vm

# Escrever para stdout (omitir -o)
python -m src.main tests/hello.pas
```

---

## ✅ Subconjunto de Pascal Suportado

**Tipos:** `integer`, `real`, `boolean`, `string`, arrays 1D com limites constantes

**Controlo de fluxo:** `if/else`, `while`, `repeat/until`, `for to/downto`

**I/O:** `readln`, `writeln`

**Operadores:** `+`, `-`, `*`, `/`, `div`, `mod`, `and`, `or`, `not`, comparações, concatenação de strings com `+`

**Funções built-in:** `length(s)`, indexação de string `s[i]`

**Subprogramas:** `procedure` e `function` com parâmetros por valor e variáveis locais

---

## 🧪 Exemplos

| Ficheiro | Descrição |
|----------|-----------|
| `tests/hello.pas` | Hello World |
| `tests/fatorial.pas` | Fatorial recursivo |
| `tests/primo.pas` | Verificação de número primo |
| `tests/binario.pas` | Conversão para binário |
| `tests/soma_array.pas` | Soma de elementos de array |

---

## 🧠 Convenção de Chamada (VM)

- **Argumentos:** offsets negativos relativos a `fp` — último argumento em `PUSHL -1`, penúltimo em `PUSHL -2`
- **Locais:** offsets positivos a partir de 1, reservados com `PUSHN k` no prólogo
- **Retorno de função:** armazenado em `STOREL 1` e deixado no topo antes de `RETURN`

---

## 🎓 Contexto

| | |
|---|---|
| UC | Processamento de Linguagens e Compiladores (PLC) |
| Curso | Licenciatura em Ciências da Computação (LCC) |
| Universidade | Universidade do Minho |
| Ano letivo | 2024/25 |
