# Java LogExpress

## Projeto Prático Final – Programação Orientada a Objetos

### 📌 Sobre o Projeto

O **JavaLog Express** é um sistema de gerenciamento de frota e simulação de fretes desenvolvido em Java com foco na aplicação dos conceitos de **Programação Orientada a Objetos (POO)**. O sistema foi criado para auxiliar uma empresa de logística no cadastro e controle de veículos, permitindo a simulação automática de custos de entrega de acordo com as características de cada veículo.

A aplicação utiliza uma estrutura orientada a objetos para representar os diferentes tipos de veículos da frota, aplicando conceitos como abstração, herança, encapsulamento e polimorfismo. O sistema permite o cadastro de vans e caminhões, armazenando os dados dinamicamente e gerando relatórios com simulações de frete.

---

### 🎯 Objetivos

* Gerenciar veículos de uma frota de transporte.
* Cadastrar vans e caminhões com suas características específicas.
* Simular automaticamente o custo de fretes.
* Armazenar veículos dinamicamente em memória.
* Aplicar os conceitos de Programação Orientada a Objetos em um projeto prático.
* Garantir a integridade dos dados por meio de validações.

---

### ⚙️ Funcionalidades

#### 🚐 Cadastro de Vans

Permite registrar vans informando placa, modelo e capacidade de carga.

#### 🚛 Cadastro de Caminhões

Permite registrar caminhões informando placa, modelo, capacidade de carga e quantidade de eixos.

#### 📦 Simulação de Fretes

Calcula automaticamente o custo de um frete com base nas regras de negócio definidas para cada tipo de veículo.

#### 📋 Relatório da Frota

Exibe todos os veículos cadastrados juntamente com suas informações e o valor estimado de um frete para 100 km.

#### ✅ Validação de Dados

Impede o cadastro de capacidades de carga inválidas, garantindo maior segurança e consistência das informações.

#### 🔄 Gerenciamento Dinâmico

Os veículos são armazenados em uma coleção dinâmica (`ArrayList`), permitindo o cadastro de quantos veículos forem necessários.

---

### 🏗️ Estrutura Orientada a Objetos

O projeto foi desenvolvido seguindo os princípios da Programação Orientada a Objetos:

* **Encapsulamento:** proteção dos atributos por meio de modificadores de acesso e métodos de acesso.
* **Herança:** reutilização de características comuns através da classe abstrata `Veiculo`.
* **Abstração:** definição de uma estrutura base para todos os veículos da frota.
* **Polimorfismo:** cálculo de frete específico para cada tipo de veículo utilizando sobrescrita de métodos.

---

### 📂 Principais Classes

* **Veiculo:** classe abstrata que representa um veículo genérico da frota.
* **Van:** especialização de veículo para entregas leves.
* **Caminhao:** especialização de veículo para transporte de cargas pesadas.
* **JavaLogExpressApp:** classe principal responsável pela interação com o usuário através do menu do sistema.

---

### 🖥️ Tecnologias Utilizadas

* Java
* Programação Orientada a Objetos (POO)
* ArrayList
* Scanner
* JDK

---

### 📈 Benefícios do Sistema

O JavaLog Express oferece uma forma simples e eficiente de gerenciar uma frota de veículos e simular custos de transporte. Além de auxiliar no controle logístico, o projeto serve como ferramenta prática para o aprendizado e aplicação dos principais conceitos da Programação Orientada a Objetos em Java.

### 👨‍💻 Desenvolvido por

Vitor Matos – Projeto acadêmico desenvolvido para a disciplina de Programação Orientada a Objetos (POO).
