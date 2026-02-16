# 🧠 Abstração em Java (POO)

Este projeto tem como objetivo demonstrar de forma prática o conceito de **Abstração** na Programação Orientada a Objetos utilizando a linguagem **Java**.

A abstração é um dos quatro pilares da POO:

- 🔹 Abstração  
- 🔹 Encapsulamento  
- 🔹 Herança  
- 🔹 Polimorfismo  

---

## 📌 Conceito

Abstração consiste em **ocultar detalhes internos de implementação** e expor apenas o comportamento essencial de um objeto.

Em termos práticos:

> Trabalhamos com "o que o objeto faz", sem precisar saber "como ele faz".

Isso reduz a complexidade do sistema e melhora a organização do código.

---

# 🏗️ Implementação da Abstração em Java

Em Java, a abstração pode ser implementada de duas formas:

1. ✅ Classes Abstratas  
2. ✅ Interfaces  

---

# 🔵 1. Classe Abstrata

Uma classe abstrata:

- É declarada com a palavra-chave `abstract`
- Pode conter métodos concretos e abstratos
- Não pode ser instanciada diretamente
- Pode possuir atributos e construtores

## 📍 Exemplo Prático

### Classe Abstrata

```java
abstract class Funcionario {

    protected String nome;
    protected double salarioBase;

    public Funcionario(String nome, double salarioBase) {
        this.nome = nome;
        this.salarioBase = salarioBase;
    }

    // Método abstrato
    public abstract double calcularSalario();

    // Método concreto
    public void exibirInformacoes() {
        System.out.println("Funcionário: " + nome);
        System.out.println("Salário Final: " + calcularSalario());
    }
}

