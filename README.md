# Boletim Escolar (ex1)

Aplicação desktop em **Java + Swing** para cadastro de **alunos**, **disciplinas**, **tipos de prova** e **notas**, com os dados gravados em um banco **MariaDB** via JDBC.

O projeto foi feito como exercício da aula 10 e segue o padrão **MVC**, com o modelo observável (`PropertyChangeListener`): a interface gráfica observa o modelo e se atualiza sozinha quando os dados mudam.

## Funcionalidades

A janela principal tem quatro abas:

| Aba | O que faz |
| --- | --- |
| **Notas** | Lança, atualiza e exclui notas, escolhendo disciplina, tipo de prova e aluno |
| **Alunos** | CRUD de alunos (nome com até 120 caracteres) |
| **Disciplinas** | CRUD de disciplinas (nome com até 80 caracteres) |
| **Tipos de Prova** | CRUD de tipos de prova, como P1, P2, Substitutiva e Exame (até 40 caracteres) |

## Tecnologias

- Java 21
- Swing (interface gráfica)
- Maven
- MariaDB e driver JDBC `mariadb-java-client` 3.5.10
- Log4j 2 (2.23.1)
- Lombok (1.18.34)
- JUnit 5 (5.11.0)

## Estrutura do projeto

```
ex1/
├── pom.xml
└── src/
    ├── main/
    │   ├── java/
    │   │   ├── module-info.java
    │   │   └── aula10/ex1/
    │   │       ├── main/         # Main.java (ponto de entrada)
    │   │       ├── model/        # Entidades, DAOs, BoletimModel e ConexaoDB
    │   │       ├── view/         # JanelaPrincipal e painéis (Swing)
    │   │       └── controller/   # Controladoras de cada tela
    │   └── resources/
    │       └── log4j2.xml
    └── test/
        └── java/aula10/ex1/AppTest.java
```

### Como o MVC está organizado

- **Modelo** (`model`): entidades `Aluno`, `Disciplina`, `TipoDeProva` e `Nota`; DAOs com as interfaces `IAlunoDAO`, `IDisciplinaDAO`, `ITipoDeProvaDAO` e `INotaDAO`; e `BoletimModel`, que aplica as regras de negócio e avisa os observadores quando algo muda.
- **Visão** (`view`): `JanelaPrincipal` e um painel para cada aba. Os painéis observam o modelo.
- **Controladoras** (`controller`): ligam os eventos da tela às operações do modelo.
- **Main**: cria o modelo, a visão e as controladoras e conecta as três partes.

## Banco de dados

O programa usa quatro tabelas:

- `alunos` (`id_aluno`, `nome_do_aluno`)
- `disciplinas` (`id_disciplina`, `disciplina`)
- `tipos_de_prova` (`id_tipo_de_prova`, `tipo_de_prova`)
- `notas` (`id_nota`, `id_disciplina`, `id_tipo_de_prova`, `id_aluno`, `nota`)

Crie essas tabelas no seu MariaDB antes de rodar o programa.

### Configurando a conexão

Os dados de acesso ficam em `src/main/java/aula10/ex1/model/ConexaoDB.java`:

```java
private static final String IPv4_SERVIDOR = "ENDERECO_DO_SERVIDOR";
private static final String PORTA = "3306";
private static final String BANCO_DE_DADOS = "NOME_DO_BANCO";
private static final String USUARIO = "SEU_USUARIO";
private static final String SENHA = "SUA_SENHA";
```

Troque os valores pelos do seu ambiente.

> **Atenção:** não envie senhas reais para o GitHub. Se o repositório for público, deixe valores de exemplo no código.

## Como executar

**Pré-requisitos:** JDK 21 ou superior, Maven e um servidor MariaDB acessível.

1. Clone o repositório:

   ```bash
   git clone https://github.com/seu-usuario/seu-repositorio.git
   cd seu-repositorio/ex1
   ```

2. Configure a conexão em `ConexaoDB.java` (veja a seção acima).

3. Compile o projeto:

   ```bash
   mvn clean compile
   ```

4. Execute a classe principal `aula10.ex1.main.Main`:

   ```bash
   mvn exec:java -Dexec.mainClass="aula10.ex1.main.Main"
   ```

   Ou, se preferir, abra o projeto no Eclipse ou IntelliJ e rode a classe `Main` direto.

Se não conseguir conectar, o programa mostra uma mensagem de erro com instruções para verificar o MariaDB e os scripts SQL.

## Testes

```bash
mvn test
```

## Autor

Projeto acadêmico desenvolvido por **SEU NOME**.
