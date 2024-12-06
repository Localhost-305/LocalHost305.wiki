# Documentação de Testes Unitários - Padrões de Desenvolvimento

## Objetivo:
Estabelecer as melhores práticas e padrões para a implementação de testes unitários no projeto, garantindo consistência, escalabilidade e qualidade no código de testes.

---

## 1. O que é Teste Unitário?

Teste unitário é uma prática de teste de software em que as menores unidades de código, como funções ou métodos, são testadas de forma isolada. O objetivo é garantir que cada unidade do sistema funcione corretamente por conta própria, sem dependências externas, como banco de dados ou serviços externos.  
Os testes unitários devem se concentrar em validar o comportamento da lógica de negócio, como transformações de dados e cálculos, para garantir que a função ou método se comporta como esperado sob diferentes condições.

---

## 2. Quem é Responsável pelo Teste Unitário?

A responsabilidade de escrever e manter os testes unitários é de quem desenvolve as funcionalidades. A pessoa que implementa a função ou o método é responsável por criar o teste unitário correspondente e também pela sua manutenção. Caso a função seja alterada, o teste unitário deve ser ajustado conforme necessário para refletir essas mudanças.  
Por exemplo, se você desenvolveu uma função que calcula a soma de dois números, você será responsável por escrever o teste unitário para garantir que essa função esteja funcionando corretamente. Caso a função seja modificada no futuro, você também deverá garantir que o teste continue válido.

---

## 3. Ferramentas e Bibliotecas Utilizadas

Para realizar testes unitários eficientes, utilizamos as seguintes ferramentas e bibliotecas:

- **JUnit 5**: Framework de testes unitários utilizado para executar e organizar os testes. O JUnit é fundamental para definir os testes e verificar os resultados.
- **Mockito**: Biblioteca usada para criar objetos mockados, permitindo simular o comportamento de dependências externas ou componentes complexos durante os testes. Mockito é útil para isolar o teste e garantir que ele se concentre apenas na lógica da função ou método em questão.
- **Testes de Front-End**: Para realizar testes unitários no front-end, utilizamos frameworks como Jest e React Testing Library (ou Vue Test Utils, dependendo do framework utilizado no front-end). Estas ferramentas permitem validar componentes individuais, interações com a interface e comportamento de renderização.

---

## 4. Estrutura dos Testes

A estrutura dos testes deve seguir a mesma árvore de diretórios do projeto principal, com os arquivos de teste correspondendo aos pacotes e classes de produção. Isso facilita a organização e localização dos testes.

### Exemplo de estrutura de diretórios:
```plaintext
src
├── main
│   ├── java
│   │   └── com
│   │       └── api
│   │           └── controllers
│   │           └── services
│   │           └── repositories
│   ├── resources
│
└── test
    ├── java
    │   └── com
    │       └── api
    │           └── controllers
    │               └── ControllerTest.java
    │           └── services
    │               └── ServiceTest.java
    │           └── repositories
    │               └── RepositoryTest.java
    ├── resources
    └── js
        └── components
            └── MyComponent.test.js
```
---

## 5. Exemplo de Teste Unitário com JUnit (Somente JUnit - Lógica Real)

Aqui, vamos demonstrar um teste unitário usando apenas o JUnit, sem a necessidade de mocks. Este exemplo testa uma função simples que realiza uma transformação de dados, como uma função de soma.

import static org.junit.jupiter.api.Assertions.*;
import org.junit.jupiter.api.Test;

public class CalculatorTest {

    // Teste: quando os números são válidos, deve retornar a soma correta
    @Test
    void testAdd_whenValidNumbers_shouldReturnCorrectSum() {
        Calculator calculator = new Calculator(); // Supondo que a classe da função 'add' se chama 'Calculator'
        
        // Testando a soma simples
        int result = calculator.add(2, 3);
        assertEquals(5, result);
        
        // Testando a soma com números grandes
        result = calculator.add(1000, 2000);
        assertEquals(3000, result);
        
        // Testando a soma de números negativos (caso a lógica permita)
        result = calculator.add(-5, 3);
        assertEquals(-2, result);
    }

    // Teste: quando a soma ultrapassa um certo valor, o comportamento deve ser alterado
    @Test
    void testAdd_whenSumGreaterThanThreshold_shouldDoubleTheSum() {
        Calculator calculator = new Calculator(); // Supondo que a classe da função 'add' se chama 'Calculator'
        
        // Testando a soma de dois números cujo valor somado é maior que 10
        int result = calculator.add(6, 5);
        assertEquals(22, result); // (6 + 5) * 2 = 22

        // Testando a soma de números com valores limítrofes
        result = calculator.add(5, 6);
        assertEquals(22, result); // (5 + 6) * 2 = 22
    }

    // Teste de falha: quando a entrada é inválida (números negativos, se aplicável)
    @Test
    void testAdd_whenNegativeNumber_shouldThrowIllegalArgumentException() {
        Calculator calculator = new Calculator(); // Supondo que a classe da função 'add' se chama 'Calculator'
        
        // Testando a entrada com números negativos, caso a lógica da função lance uma exceção
        IllegalArgumentException exception = assertThrows(IllegalArgumentException.class, () -> {
            calculator.add(-1, 5);
        });
        
        // Verificando a mensagem da exceção
        assertEquals("Os números devem ser positivos", exception.getMessage());
    }

    // Teste de falha: quando ambos os números são negativos
    @Test
    void testAdd_whenBothNumbersNegative_shouldThrowIllegalArgumentException() {
        Calculator calculator = new Calculator();
        
        // Testando a entrada com ambos os números negativos
        IllegalArgumentException exception = assertThrows(IllegalArgumentException.class, () -> {
            calculator.add(-1, -5);
        });
        
        // Verificando a mensagem da exceção
        assertEquals("Os números devem ser positivos", exception.getMessage());
    }

    // Teste: quando os números são zero
    @Test
    void testAdd_whenZeroValues_shouldReturnZero() {
        Calculator calculator = new Calculator();
        
        // Testando soma de zero com outro número
        int result = calculator.add(0, 5);
        assertEquals(5, result);
        
        // Testando soma de zero com zero
        result = calculator.add(0, 0);
        assertEquals(0, result);
    }
}

Neste exemplo, add é uma função que soma dois números com uma lógica adicional. O teste unitário valida diferentes cenários, como a soma de números válidos, o comportamento quando a soma excede um determinado valor (neste caso, 10), o tratamento de números negativos e casos em que um dos números é zero.

Os testes abordam:

Soma de números válidos: Verificando se a soma de dois números funciona corretamente.

Comportamento especial quando a soma é maior que 10: Caso a soma dos dois números ultrapasse 10, o resultado é o dobro da soma.

Entradas inválidas (números negativos): Validando se a função lança uma exceção quando os números passados são negativos, conforme a lógica da função.
Soma com zero: Garantindo que a soma de zero com outro número seja tratada corretamente.

Não há dependências externas, e o foco está em validar a lógica da função, sem necessidade de mocks ou outras simulações, já que estamos apenas testando o comportamento esperado da função add em diferentes cenários.

---

## 6. Exemplo de Teste Unitário Usando Mockito (Testando uma Função Isolada)

Agora, vamos demonstrar o uso de Mockito para isolar a função que está sendo testada, simulando o comportamento de dependências externas, como um repositório ou serviço. Nesse caso, o objetivo é testar o comportamento de uma função sem se preocupar com o comportamento real de suas dependências.
import static org.mockito.Mockito.*;
import static org.junit.jupiter.api.Assertions.*;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;


@ExtendWith(MockitoExtension.class)
public class SomeServiceTest {

    @Mock
    private SomeRepository someRepository;

    @InjectMocks
    private SomeService someService;

    // Teste: quando o repositório retorna dados válidos
    @Test
    void testServiceMethod_whenRepositoryReturnsData_shouldReturnCorrectResult() {
        // Configurando o mock do repositório
        when(someRepository.getData()).thenReturn("Mocked Data");

        // Chamando o método da classe de serviço
        String result = someService.getData();
        
        // Verificando se o resultado é o esperado
        assertEquals("Mocked Data", result);
    }

    // Teste: quando o repositório retorna dados nulos
    @Test
    void testServiceMethod_whenRepositoryReturnsNull_shouldHandleNullData() {
        // Configurando o mock do repositório para retornar null
        when(someRepository.getData()).thenReturn(null);

        // Chamando o método da classe de serviço
        String result = someService.getData();
        
        // Verificando se a função lida com null corretamente
        assertNull(result, "Resultado deve ser nulo quando o repositório retornar null");
    }

    // Teste: quando o repositório lança uma exceção
    @Test
    void testServiceMethod_whenRepositoryThrowsException_shouldHandleException() {
        // Configurando o mock para lançar uma exceção
        when(someRepository.getData()).thenThrow(new RuntimeException("Erro ao acessar o repositório"));

        // Chamando o método da classe de serviço e verificando se a exceção é tratada corretamente
        RuntimeException exception = assertThrows(RuntimeException.class, () -> {
            someService.getData();
        });

        // Verificando a mensagem da exceção
        assertEquals("Erro ao acessar o repositório", exception.getMessage());
    }

    // Teste: verificar quantas vezes o repositório foi chamado
    @Test
    void testServiceMethod_whenCalled_multipleTimes_shouldInvokeRepositoryCorrectly() {
        // Configurando o mock do repositório para retornar dados válidos
        when(someRepository.getData()).thenReturn("Mocked Data");

        // Chamando o método da classe de serviço várias vezes
        someService.getData();
        someService.getData();
        someService.getData();

        // Verificando se o método do repositório foi chamado 3 vezes
        verify(someRepository, times(3)).getData();
    }
}

Neste exemplo, usamos o Mockito para simular o comportamento do repositório (SomeRepository) e garantir que a classe de serviço (SomeService) funcione de maneira correta, independentemente da implementação real do repositório. A vantagem do uso de mocks é que podemos testar a lógica da classe de serviço isoladamente, sem precisar de um repositório real, o que torna os testes mais rápidos e confiáveis.

Com as melhorias, o código de testes agora cobre diferentes cenários:

Dados válidos retornados pelo repositório.

Dados nulos retornados pelo repositório.

Exceções lançadas pelo repositório.

Verificação do número de interações com o repositório.

Esses testes garantem que o comportamento do serviço seja validado em diversas situações, incluindo condições de erro e situações não ideais. Isso torna os testes mais robustos e prontos para lidar com diferentes casos de uso e falhas potenciais.

---

## 7. Como Rodar os Testes Unitários

### No Front-End:
Para rodar os testes unitários no front-end, normalmente utilizamos o Jest. Com o Jest, você pode rodar os testes de forma simples com o seguinte comando:

npm test

## No Back-End

No back-end, os testes podem ser executados usando o Maven, dependendo da configuração do seu projeto. Para rodar os testes no Maven, use o comando:

MVN Test

---

## 8. Exemplos de Boas Práticas

- **Cobertura de Testes**: Assegure-se de que o código tenha uma boa cobertura de testes, especialmente nas camadas de serviços e controladores.
- **Testes Independentes**: Cada teste deve ser independente. Não deve haver dependência entre os testes, nem ordens de execução.
- **Limpeza de Dados**: Use o `@Transactional` para garantir que dados inseridos durante os testes sejam limpos automaticamente após a execução do teste.
- **Testar Comportamento Esperado e Exceções**: Não apenas valide os cenários de sucesso, mas também os cenários de erro e exceções.
- **Nomes Claros para Testes**: O nome do método de teste deve refletir claramente o comportamento que está sendo testado.

# Exemplo de boas práticas para nome de métodos de teste:
@Test
void testCreateNewUser_whenValidInput_shouldReturnUser() {
    // Código do teste
}

@Test
void testCreateNewUser_whenInvalidInput_shouldThrowException() {
    // Código do teste
}

---

## 9. Conclusão

Seguindo as práticas descritas nesta documentação, os testes serão mais eficientes, escaláveis e com boa cobertura. A padronização no uso do JUnit 5 para testes unitários, Mockito para isolar dependências, e ferramentas de teste no front-end como Jest contribui para a consistência no código de testes. Além disso, garante a fácil manutenção e evolução da base de testes para novos colaboradores.