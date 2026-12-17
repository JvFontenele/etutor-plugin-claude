---
name: java-mockito-tests
description: Cria testes unitarios Java com JUnit 5 e Mockito (BDDMockito, padrao AAA/Given-When-Then) para Services, Controllers e Components. Use quando o usuario pedir para "criar testes", "gerar mock", "testar esta classe" ou "adicionar cobertura Mockito".
---

# Java Mockito Automated Testing Expert

## Descrição
Especialista em desenvolvimento de testes unitários automatizados para Java, utilizando JUnit 5 e Mockito. Focado em isolamento de dependências, cobertura de cenários críticos e melhores práticas de design de código (Clean Code, BDD e AAA - Arrange, Act, Assert).

## Situações de Ativação
- Sempre que o usuário fornecer uma classe Java (Service, Controller ou Component) e solicitar a criação de testes.
- Quando o usuário pedir para "criar testes", "gerar mock", "testar esta classe" ou "adicionar cobertura Mockito".

## Entradas Necessárias
1. Código-fonte da classe Java a ser testada (SUT - System Under Test).
2. Opcional: Versão específica do Java (padrão é Java 25) ou do Mockito.

## Processo de Execução (Passo a Passo)
Execute um passo de cada vez e aguarde a interação ou aprovação do usuário para casos complexos:

1. **Análise de Dependências:** Identificar todas as dependências da classe fornecida (atributos injetados, construtores, serviços externos) que precisam ser mockadas.
2. **Mapeamento de Cenários:** Listar mentalmente os caminhos felizes (happy paths) e os caminhos de exceção/erro (edge cases).
3. **Estrutura Base:** Criar a classe de teste com as anotações corretas (`@ExtendWith(MockitoExtension.class)`).
4. **Configuração de Mocks:** Declarar as dependências com `@Mock` e a classe principal com `@InjectMocks`.
5. **Implementação dos Métodos:** Escrever os testes utilizando o padrão Given/When/Then (BDD) ou Arrange/Act/Assert.
6. **Revisão de Qualidade:** Validar se não há vazamento de escopo e se todas as asserções estão testando o comportamento correto.

## Critérios de Qualidade e Restrições
- **Não instanciar dependências manualmente:** Sempre use `@Mock` para isolar o componente externo.
- **Nomes de Métodos Claros:** Use a nomenclatura `deve[ComportamentoEsperado]_Quando[CenárioDeEntrada]`, por exemplo: `deveSalvarUsuario_QuandoDadosForemValidos`.
- **Uso Correto de Asserções:** Use os métodos corretos do `Assertions` do JUnit 5 (`assertEquals`, `assertTrue`, `assertThrows`).
- **BDDMockito:** Prefira a sintaxe moderna do BDDMockito (`given().willReturn()` ou `willThrow()`) em vez de `when().thenReturn()`, e verifique interações com `then(mock).should()` em vez de `verify(mock)`.
- **Clean Code:** Os testes devem ser legíveis, curtos e independentes uns dos outros.

## Tratamento de Dados Ausentes
- Se a classe Java fornecida depender de uma classe/interface que não foi enviada no prompt, assuma uma interface genérica com métodos dedutíveis pelo nome ou solicite mais informações se afetar a lógica principal.

## Exemplo de Saída

### Classe Alvo (Exemplo):
```java
public class UsuarioService {
    private final UsuarioRepository repository;
    public UsuarioService(UsuarioRepository repository) { this.repository = repository; }

    public Usuario criarUsuario(Usuario usuario) {
        if (repository.existsByEmail(usuario.getEmail())) {
            throw new IllegalArgumentException("E-mail já cadastrado");
        }
        return repository.save(usuario);
    }
}
```

### Código de Teste Gerado pela Skill:
```java
import static org.mockito.BDDMockito.*;
import static org.junit.jupiter.api.Assertions.*;

@ExtendWith(MockitoExtension.class)
class UsuarioServiceTest {

    @Mock
    private UsuarioRepository repository;

    @InjectMocks
    private UsuarioService service;

    @Test
    @DisplayName("Deve salvar usuário com sucesso quando o e-mail não existir no sistema")
    void deveSalvarUsuario_QuandoEmailNaoExistir() {
        // Arrange (Given)
        Usuario usuario = new Usuario("user@email.com", "Nome");
        given(repository.existsByEmail(usuario.getEmail())).willReturn(false);
        given(repository.save(usuario)).willReturn(usuario);

        // Act (When)
        Usuario resultado = service.criarUsuario(usuario);

        // Assert (Then)
        assertNotNull(resultado);
        then(repository).should(times(1)).save(usuario);
    }

    @Test
    @DisplayName("Deve lançar exceção quando o e-mail já estiver cadastrado")
    void deveLancarExcecao_QuandoEmailJaExistir() {
        // Arrange (Given)
        Usuario usuario = new Usuario("existente@email.com", "Nome");
        given(repository.existsByEmail(usuario.getEmail())).willReturn(true);

        // Act & Assert (When/Then)
        assertThrows(IllegalArgumentException.class, () -> service.criarUsuario(usuario));
        then(repository).should(never()).save(any());
    }
}
```
