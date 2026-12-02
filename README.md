<h1 align="center">🍽️ Sabor Express</h1>

<p align="center">
  Aplicativo de terminal em Python para cadastro e gerenciamento de restaurantes.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Interface-CLI-black?style=for-the-badge&logo=gnubash&logoColor=white" alt="CLI">
  <img src="https://img.shields.io/badge/Status-Em%20desenvolvimento-yellow?style=for-the-badge" alt="Status">
  <img src="https://img.shields.io/badge/ADS-4%C2%BA%20per%C3%ADodo-blue?style=for-the-badge" alt="ADS 2º período">
</p>

---

## 📌 Sobre o projeto

O **Sabor Express** é uma aplicação de linha de comando (CLI) criada para praticar os fundamentos de programação em Python. Ela simula o back-office de um sistema de delivery, permitindo cadastrar e listar restaurantes por meio de um menu interativo.

Projeto desenvolvido por mim durante o **4º período do curso de Análise e Desenvolvimento de Sistemas (ADS)**, com foco em lógica de programação, organização de código e boas práticas desde o início.

## ✨ Funcionalidades

| Opção | Funcionalidade | Status |
|:-----:|----------------|:------:|
| 1 | Cadastrar restaurante | ✅ Pronto |
| 2 | Listar restaurantes cadastrados | ✅ Pronto |
| 3 | Ativar / desativar restaurante | 🚧 Em desenvolvimento |
| 4 | Sair do aplicativo | ✅ Pronto |

Também inclui:

- Banner em ASCII art na abertura do programa
- Limpeza de tela entre as telas para uma navegação mais limpa
- Tratamento de entradas inválidas (letras, números fora do menu, etc.)

## 🛠️ Tecnologias

- **Python 3**
- Módulo padrão `os` (nenhuma dependência externa)

## 🚀 Como executar

**Pré-requisito:** ter o [Python 3](https://www.python.org/downloads/) instalado.

```bash
# 1. Clone o repositório
git clone https://github.com/LucasAMARAL1411996/projeto-sabor-express.git

# 2. Entre na pasta do projeto
cd projeto-sabor-express

# 3. Execute o programa
python app.py
```

> ⚠️ **Nota:** a limpeza de tela usa o comando `cls`, então o programa foi pensado para rodar no **Windows**. Veja a seção "Próximos passos" para a versão multiplataforma.

## 🖥️ Como funciona

```
Menu principal
 ├── 1. Cadastrar restaurante  → pede o nome e adiciona à lista
 ├── 2. Listar restaurantes    → exibe todos os cadastrados
 ├── 3. Ativar restaurante     → (em desenvolvimento)
 └── 4. Sair                   → encerra o aplicativo
```

## 🧱 Estrutura do código

O código foi dividido em funções pequenas, cada uma com uma única responsabilidade:

| Função | Responsabilidade |
|--------|------------------|
| `main()` | Ponto de entrada: monta a tela inicial e chama o menu |
| `exibir_nome_do_programa()` | Exibe o banner em ASCII |
| `exibir_opcoes()` | Mostra as opções do menu |
| `escolher_opcao()` | Lê a entrada do usuário e direciona para a função correta |
| `cadastrar_novo_restaurante()` | Adiciona um novo restaurante à lista |
| `listar_restaurantes()` | Percorre e exibe os restaurantes |
| `exibir_subtitulo()` | Limpa a tela e exibe o título de cada seção |
| `voltar_ao_menu_principal()` | Retorna ao menu após cada ação |
| `opcao_invalida()` | Trata opções inexistentes |
| `finalizar_app()` | Encerra o aplicativo |

## 📚 Conceitos praticados

- Funções e modularização do código
- Listas e laços de repetição (`for`)
- Estruturas condicionais (`if / elif / else`)
- Tratamento de exceções com `try / except`
- Entrada e saída de dados no terminal
- Formatação de strings com f-strings
- Uso do `if __name__ == '__main__'`

## 🔮 Próximos passos

- [ ] Implementar a ativação/desativação de restaurantes
- [ ] Armazenar os dados como dicionários (nome, categoria e status)
- [ ] Tornar a limpeza de tela multiplataforma (Windows, Linux e macOS)
- [ ] Trocar o `except` genérico por `except ValueError`
- [ ] Evitar chamadas recursivas ao `main()` usando um laço `while`
- [ ] Persistir os dados em arquivo (JSON) ou banco de dados
- [ ] Refatorar em orientação a objetos (classe `Restaurante`)
- [ ] Adicionar testes automatizados

## 👨‍💻 Autor

**Lucas Gilson Amaral Santos**
Estudante de Análise e Desenvolvimento de Sistemas (Cursando)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/lucas-amaral-08112b35a)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/LucasAMARAL14111996)

---

<p align="center">Feito com 💙 e muito aprendizado durante a graduação.</p>
