# Atividade: Primeiro Teste de Software

**Estudante(s):** [a confirmar]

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

Evidências do Qase pendentes.

## Execução
Pendente de execução manual e registro no Qase.

## Defeito encontrado
Pendente de confirmação e publicação da issue.

## Respostas às perguntas para refletir
1. O resultado esperado é definido antes da execução para estabelecer um critério independente e evitar aceitar um comportamento incorreto como normal.
2. O caso de teste descreve o procedimento e o comportamento esperado. O relatório de defeito registra a divergência observada e permite reproduzi-la e corrigi-la. Ambos garantem rastreabilidade.
3. Não. Os quatro casos cobrem apenas algumas situações. Testes demonstram a presença de defeitos, mas não comprovam sua ausência.
4. Eu priorizaria o checkout, a validação dos campos obrigatórios, a remoção de produtos e a conferência dos valores do carrinho, pois afetam diretamente as vendas.
5. A resposta está na seção Classificação do teste realizado.
6. Não é unitário porque verifica o sistema completo sem isolar funções do código. Não é de carga porque não simula muitos usuários simultâneos nem mede o comportamento sob demanda elevada.
