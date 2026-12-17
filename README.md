# Referência rápida: DigiKeyboard (Digispark)

Guia de consulta para programar o **Digispark (ATtiny85)** como teclado USB usando a biblioteca `DigiKeyboard`: funções, modificadores, códigos de teclas e atalhos prontos do Windows.

## Índice

- [Começando](#começando)
- [Funções principais](#funções-principais)
- [Modificadores](#modificadores)
- [Teclas](#teclas)
- [Atalhos úteis do Windows](#atalhos-úteis-do-windows)
- [Dicas](#dicas)

## Começando

1. Instale a placa **Digistump AVR Boards** na Arduino IDE.
2. Selecione a placa **Digispark (Default - 16.5mhz)**.
3. Clique em **Upload** e só conecte o Digispark quando a IDE pedir.

Exemplo mínimo (abre o Executar, digita `explorer` e dá Enter):

```cpp
#include "DigiKeyboard.h"

void setup() {
  DigiKeyboard.sendKeyStroke(0);                    // inicializa o teclado
  DigiKeyboard.delay(2000);                         // espera o PC reconhecer o dispositivo

  DigiKeyboard.sendKeyStroke(KEY_R, MOD_GUI_LEFT);  // Win+R
  DigiKeyboard.delay(500);
  DigiKeyboard.print("explorer");
  DigiKeyboard.sendKeyStroke(KEY_ENTER);

  DigiKeyboard.delay(1500);                                // espera a janela abrir
  DigiKeyboard.sendKeyStroke(KEY_ARROW_UP, MOD_GUI_LEFT);  // Win+↑ (maximiza)
}

void loop() {}  // roda só uma vez
```

## Funções principais

| Função | O que faz |
|---|---|
| `sendKeyStroke(tecla)` | Aperta e solta uma tecla |
| `sendKeyStroke(tecla, modificador)` | Aperta uma combinação (ex: Ctrl+C) |
| `print("texto")` | Digita um texto |
| `println("texto")` | Digita o texto e dá Enter |
| `delay(ms)` | Espera (use no lugar do `delay()` normal) |
| `sendKeyStroke(0)` | Inicializa o teclado (use no começo) |

## Modificadores

| Constante | Tecla | Hex |
|---|---|---|
| `MOD_CONTROL_LEFT` | Ctrl | `0x01` |
| `MOD_SHIFT_LEFT` | Shift | `0x02` |
| `MOD_ALT_LEFT` | Alt | `0x04` |
| `MOD_GUI_LEFT` | Windows | `0x08` |
| `MOD_CONTROL_RIGHT` | Ctrl direito | `0x10` |
| `MOD_SHIFT_RIGHT` | Shift direito | `0x20` |
| `MOD_ALT_RIGHT` | Alt direito / AltGr | `0x40` |
| `MOD_GUI_RIGHT` | Windows direito | `0x80` |

Para combinar vários, use `|`:

```cpp
DigiKeyboard.sendKeyStroke(KEY_ESC, MOD_CONTROL_LEFT | MOD_SHIFT_LEFT);  // Ctrl+Shift+Esc
```

## Teclas

| Constante | Hex | Tecla |
|---|---|---|
| `KEY_A` ... `KEY_Z` | `0x04`–`0x1D` | Letras |
| `KEY_1` ... `KEY_9`, `KEY_0` | `0x1E`–`0x27` | Números |
| `KEY_ENTER` | `0x28` | Enter |
| `KEY_ESC` | `0x29` | Esc |
| `KEY_BACKSPACE` | `0x2A` | Backspace |
| `KEY_TAB` | `0x2B` | Tab |
| `KEY_SPACE` | `0x2C` | Espaço |
| `KEY_F1` ... `KEY_F12` | `0x3A`–`0x45` | Teclas de função |
| `KEY_PRINTSCREEN` | `0x46` | Print Screen |
| `KEY_INSERT` | `0x49` | Insert |
| `KEY_HOME` | `0x4A` | Home |
| `KEY_PAGE_UP` | `0x4B` | Page Up |
| `KEY_DELETE` | `0x4C` | Delete |
| `KEY_END` | `0x4D` | End |
| `KEY_PAGE_DOWN` | `0x4E` | Page Down |
| `KEY_ARROW_RIGHT` | `0x4F` | → |
| `KEY_ARROW_LEFT` | `0x50` | ← |
| `KEY_ARROW_DOWN` | `0x51` | ↓ |
| `KEY_ARROW_UP` | `0x52` | ↑ |

> Se alguma constante não existir na sua versão da lib, use o hex direto: `sendKeyStroke(0x52, MOD_GUI_LEFT)`.

## Atalhos úteis do Windows

### Janelas e sistema

```cpp
DigiKeyboard.sendKeyStroke(KEY_R, MOD_GUI_LEFT);                          // Win+R: Executar
DigiKeyboard.sendKeyStroke(KEY_E, MOD_GUI_LEFT);                          // Win+E: Explorer
DigiKeyboard.sendKeyStroke(KEY_D, MOD_GUI_LEFT);                          // Win+D: mostrar área de trabalho
DigiKeyboard.sendKeyStroke(KEY_L, MOD_GUI_LEFT);                          // Win+L: bloquear PC
DigiKeyboard.sendKeyStroke(KEY_I, MOD_GUI_LEFT);                          // Win+I: Configurações
DigiKeyboard.sendKeyStroke(KEY_X, MOD_GUI_LEFT);                          // Win+X: menu de power user
DigiKeyboard.sendKeyStroke(KEY_TAB, MOD_ALT_LEFT);                        // Alt+Tab: trocar janela
DigiKeyboard.sendKeyStroke(KEY_F4, MOD_ALT_LEFT);                         // Alt+F4: fechar janela
DigiKeyboard.sendKeyStroke(KEY_ESC, MOD_CONTROL_LEFT | MOD_SHIFT_LEFT);   // Ctrl+Shift+Esc: Gerenciador de Tarefas
DigiKeyboard.sendKeyStroke(KEY_ARROW_UP, MOD_GUI_LEFT);                   // Win+↑: maximizar
DigiKeyboard.sendKeyStroke(KEY_ARROW_DOWN, MOD_GUI_LEFT);                 // Win+↓: minimizar/restaurar
DigiKeyboard.sendKeyStroke(KEY_ARROW_LEFT, MOD_GUI_LEFT);                 // Win+←: encaixar à esquerda
DigiKeyboard.sendKeyStroke(KEY_ARROW_RIGHT, MOD_GUI_LEFT);                // Win+→: encaixar à direita
```

### Edição

```cpp
DigiKeyboard.sendKeyStroke(KEY_C, MOD_CONTROL_LEFT);   // Ctrl+C: copiar
DigiKeyboard.sendKeyStroke(KEY_V, MOD_CONTROL_LEFT);   // Ctrl+V: colar
DigiKeyboard.sendKeyStroke(KEY_X, MOD_CONTROL_LEFT);   // Ctrl+X: recortar
DigiKeyboard.sendKeyStroke(KEY_A, MOD_CONTROL_LEFT);   // Ctrl+A: selecionar tudo
DigiKeyboard.sendKeyStroke(KEY_Z, MOD_CONTROL_LEFT);   // Ctrl+Z: desfazer
DigiKeyboard.sendKeyStroke(KEY_S, MOD_CONTROL_LEFT);   // Ctrl+S: salvar
```

### Navegador

```cpp
DigiKeyboard.sendKeyStroke(KEY_T, MOD_CONTROL_LEFT);   // Ctrl+T: nova aba
DigiKeyboard.sendKeyStroke(KEY_W, MOD_CONTROL_LEFT);   // Ctrl+W: fechar aba
DigiKeyboard.sendKeyStroke(KEY_L, MOD_CONTROL_LEFT);   // Ctrl+L: foca na barra de endereço
DigiKeyboard.sendKeyStroke(KEY_F5);                    // F5: recarregar
```

## Dicas

- **Sempre coloque `delay` entre ações.** O Windows precisa de tempo para abrir janelas (500 a 1500 ms geralmente resolve).
- **Layout de teclado:** o `print()` usa layout US. Em teclado ABNT2, caracteres como `/`, `?`, `;`, `"` e `\` podem sair errados. Para contornar, use `sendKeyStroke` com hex ou digite os comandos sem esses caracteres.
- **Win+R + `print`** é mais confiável do que digitar no menu Iniciar, porque a busca do Iniciar pode demorar para abrir e perder as primeiras letras.
