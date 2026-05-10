# Exercício Aula 131 - Post e Comments

Este é um exercício de **Programação Orientada a Objetos (OOP)** em C# que demonstra a simulação de um sistema de posts e comentários, similar a redes sociais.

## 📋 Descrição

O projeto implementa um sistema simples mas completo de posts e comentários. Permite criar posts com título, conteúdo, data e quantidade de likes, além de adicionar e remover comentários dos posts de forma dinâmica através de uma coleção gerenciada.

## 🏗️ Estrutura do Projeto

```
Exercicioaula131/
├── Entities/
│   ├── Post.cs         # Classe que representa um post
│   └── Comment.cs      # Classe que representa um comentário
├── Program.cs          # Ponto de entrada da aplicação
└── Exercicioaula131.csproj
```

## 🎯 Classes Principais

### Post
Representa um post na rede social com os seguintes atributos:
- **Moment**: `DateTime` - Data e hora do post
- **Title**: `string` - Título do post
- **Content**: `string` - Conteúdo/texto do post
- **Likes**: `int` - Quantidade de likes
- **Comments**: `List<Comment>` - Lista de comentários associados

**Construtores**:
- Construtor padrão (sem parâmetros)
- Construtor parametrizado com dados iniciais

**Métodos**:
- `AddComment(Comment comment)`: Adiciona um comentário ao post
- `RemoveComment(Comment comment)`: Remove um comentário do post
- `ToString()`: Retorna a representação em string do post com todos os comentários formatados

### Comment
Representa um comentário com:
- **Text**: `string` - Texto do comentário

**Construtores**:
- Construtor padrão (sem parâmetros)
- Construtor parametrizado com texto inicial

## 📚 Conceitos de OOP Aplicados

### 1. **Encapsulamento**
- Uso de **Properties** (get/set) para controlar acesso aos atributos
- Atributos privados protegidos por propriedades públicas

### 2. **Abstração**
- A classe `Post` abstrai o conceito de uma publicação em rede social
- A classe `Comment` abstrai o conceito de um comentário

### 3. **Relacionamento entre Entidades**
- Relacionamento **um-para-muitos**: Um `Post` pode ter múltiplos `Comment`s
- A agregação é implementada através de `List<Comment>`

### 4. **Construtores**
- Construtores padrão e parametrizados para flexibilidade na criação de objetos
- Inicialização automática da `List<Comment>` vazia

### 5. **Coleções Genéricas (List<T>)**
- Uso de `List<Comment>` para gerenciar dinamicamente comentários
- Métodos `.Add()` e `.Remove()` para manipulação de coleções

### 6. **Sobrescrita de Métodos**
- Override do método `ToString()` para representação customizada do objeto
- Retorno formatado e legível para exibição

### 7. **StringBuilder**
- Utilização de `StringBuilder` para construir strings de forma eficiente
- Evita múltiplas alocações de memória durante concatenação

## 🚀 Como Executar

### Pré-requisitos
- .NET 10 instalado
- Visual Studio Community 2026 ou superior

### Passos

1. Abra o projeto no Visual Studio
2. Execute com `Ctrl + F5` ou use o terminal:
   ```powershell
   cd Exercicioaula131
   dotnet run
   ```

## 📝 Exemplo de Uso

```csharp
// Criar comentários
Comment c1 = new Comment("Have a nice trip!");
Comment c2 = new Comment("Wow that's awesome!");

// Criar post
Post p1 = new Post(
    DateTime.Parse("21/06/2018 13:05:44"),
    "Traveling to New Zealand",
    "I'm going to visit this wonderful country!",
    12);

// Adicionar comentários ao post
p1.AddComment(c1);
p1.AddComment(c2);

// Exibir post com todos os seus comentários
Console.WriteLine(p1);
```

### Saída Esperada
```
Traveling to New Zealand
12 Likes - 06/21/2018 13:05:44
I'm going to visit this wonderful country!
Comments:
Have a nice trip!
Wow that's awesome!
```

## 🛠️ Tecnologias Utilizadas

- **Linguagem**: C#
- **.NET Version**: 10.0
- **IDE**: Visual Studio Community 2026
- **Paradigma**: Programação Orientada a Objetos (OOP)

## 📖 Padrões de Design Utilizados

- **Domain Model**: Cada classe representa uma entidade do domínio
- **Value Object**: Implícito no uso de tipos primitivos como propriedades
- **Collection Pattern**: Uso de coleções para gerenciar múltiplas entidades

## ✅ Pontos-Chave do Exercício

- ✨ Prática de design de classes coesas e bem estruturadas
- ✨ Demonstração de relacionamento entre entidades
- ✨ Implementação de operações CRUD (Create, Read, Update, Delete) básicas
- ✨ Formatação adequada de output
- ✨ Boas práticas de nomenclatura e organização de código

## 📞 Autor

Desenvolvido como exercício de aprendizado em Programação Orientada a Objetos com C# e .NET 10.
