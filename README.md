# Atividade: Primeiro Teste de Software

**Estudante:** Hugo Symon

**Curso e período:** Bacharelado em Sistemas de Informação, 8º período

**Disciplina:** Teste de Software

## Sistema testado
SauceDemo (https://www.saucedemo.com/)

## Classificação do teste realizado
- **Nível — Sistema:** verifica a loja inteira pela interface.
- **Objetivo — Funcional:** verifica o comportamento das funcionalidades.
- **Visão do código — Caixa-preta:** considera entradas e saídas sem analisar o código.
- **Execução — Dinâmico:** utiliza o sistema em funcionamento.
- **Modo — Manual:** os passos e resultados devem ser conferidos por uma pessoa.
- **Motivo — Teste novo:** primeira execução formal dos casos.

## Casos de teste
- CT-01: Login com credenciais válidas.
- CT-02: Login com senha incorreta.
- CT-03: Adicionar produto ao carrinho.
- CT-04: Imagens dos produtos com o usuário problem_user.

![CT-01](ct-01.png)

![CT-02](ct-02.png)

![CT-03](ct-03.png)

![CT-04](ct-04.png)

## Execução
A execução manual tem capturas do CT-02, CT-03 e CT-04. O CT-01 na tabela corresponde à verificação assistida no Chrome local, pois não há uma captura separada desse caso na execução manual.

| Caso | Resultado observado | Veredito da verificação |
| --- | --- | --- |
| CT-01 | A página Products foi exibida. | Passed |
| CT-02 | O login foi recusado com uma mensagem de credenciais inválidas. | Passed |
| CT-03 | O botão mudou para Remove e o carrinho mostrou 1. | Passed |
| CT-04 | Seis produtos exibiram a mesma imagem. | Failed |

[CT-02: login recusado](manual-ct-02.png) · [CT-03: produto adicionado](manual-ct-03-catalogo.png) · [CT-03: carrinho](manual-ct-03-carrinho.png) · [CT-04: imagens repetidas](manual-ct-04.png)

[Ciclo 1 no Qase](https://app.qase.io/run/ECQ/dashboard/1)

![Resumo do Ciclo 1 no Qase](execucao.png)

## Defeito encontrado
O CT-04 mostrou a mesma foto de um cachorro em produtos diferentes. [Captura da verificação assistida](saucedemo-ct-04.png). [Issue #1](https://github.com/hugosymon/relatorio-de-bugs-lab/issues/1).

## Respostas às perguntas para refletir
1. O resultado esperado é definido antes da execução para estabelecer um critério independente e evitar aceitar um comportamento incorreto como normal.
2. O caso de teste descreve o procedimento e o comportamento esperado. O relatório de defeito registra a divergência observada e permite reproduzi-la e corrigi-la. Ambos garantem rastreabilidade.
3. Não. Os quatro casos cobrem apenas algumas situações. Testes demonstram a presença de defeitos, mas não comprovam sua ausência.
4. Eu priorizaria o checkout, a validação dos campos obrigatórios, a remoção de produtos e a conferência dos valores do carrinho, pois afetam diretamente as vendas.
5. A resposta está na seção Classificação do teste realizado.
6. Não é unitário porque verifica o sistema completo sem isolar funções do código. Não é de carga porque não simula muitos usuários simultâneos nem mede o comportamento sob demanda elevada.
