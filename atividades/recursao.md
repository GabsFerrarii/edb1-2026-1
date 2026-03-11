# Atividade 0 - Algoritmos de Recursão

**Aluno:** Gabriel Ferreira Cavalcante  
**Matrícula:** 20250035736  
**Disciplina:** Estrutura de Dados Básicas 1 [IMD0029]  
**Docente:** João Guilherme Domingos de Oliveira  

**Repositório:** [https://github.com/GabsFerrarii/edb1-2026-1](https://github.com/GabsFerrarii/edb1-2026-1)

---

### 1. Soma

**Versão Recursiva com Recursão em Cauda:**
```cpp
int soma_cauda(int a, int b) {
    if (a == 0) return b;
    return soma_cauda(a - 1, b + a);
}
```

**Versão Iterativa:**
```cpp
int soma_iterativa(int a) {
    int b = 0;
    while (a != 0) {
        b = b + a;
        a = a - 1;
    }
    return b;
}
```

---

### 2. Multiplicação

**Versão Recursiva com Recursão em Cauda:**
```cpp
int multiplica_cauda(int a, int b, int c) {
    if (b == 0) return c;
    return multiplica_cauda(a, b - 1, c + a);
}
```

**Versão Iterativa:**
```cpp
int multiplica_iterativo(int a, int b) {
    int c = 0;
    while (b != 0) {
        c = c + a;
        b = b - 1;
    }
    return c;
}
```

---

### 3. Fatorial

**Versão Recursiva com Recursão em Cauda:**
```cpp
int fatorial_cauda(int a, int b) {
    if (a == 0) return b;
    return fatorial_cauda(a - 1, b * a);
}
```

**Versão Iterativa:**
```cpp
int fatorial_iterativo(int a) {
    int b = 1;
    while (a != 0) {
        b = b * a;
        a = a - 1;
    }
    return b;
}
```