# 👋 Hello World em C++

![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=for-the-badge&logo=c%2B%2B&logoColor=white)
![Status](https://img.shields.io/badge/status-concluído-brightgreen?style=for-the-badge)

---

## 📌 Sobre o projeto

Este é um projeto simples em C++ criado para praticar a estrutura básica da linguagem e entender a entrada e saída de dados no console.

---

## ⚙️ Tecnologias utilizadas

- C++
- Compilador (GCC / MinGW / Visual Studio)

---

## 💻 Código

```cpp
#include <iostream>

int main() {
    std::cout << "Hello World!" << std::endl;

    std::cin.get(); // Mantém o console aberto (útil em Windows)
    return 0;
}
