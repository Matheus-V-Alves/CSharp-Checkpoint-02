# Sistema de Processamento de Pagamentos

Este projeto é uma aplicação console desenvolvida em C# que simula um sistema de pagamentos robusto, permitindo operações via **Cartão de Crédito** e **Boleto Bancário**.

## Integrantes
* Nicolas RM556617
* Dayana RM558023
* Matheus RM555177
* Gustavo A. RM559098
* Gustavo M. RM556289

**readme feito com llm.

## Tecnologias Utilizadas
* **Linguagem:** C#
* **Framework:** .NET 9.0
* **Paradigma:** Programação Orientada a Objetos (POO)

## Arquitetura e Boas Práticas
O projeto foi construído focando nos pilares da POO e em práticas de mercado:

1.  **Abstração e Herança:** Utilizamos uma classe abstrata `Pagamento` que serve como base para todos os métodos de pagamento, garantindo que propriedades como `Valor` e `Data` sejam consistentes.
2.  **Polimorfismo:** O método `ProcessarPagamento()` é sobrescrito (`override`) em cada subclasse para fornecer um comportamento específico para Cartão e Boleto.
3.  **Tipagem Rigorosa:** Para valores monetários, utilizamos o tipo `decimal`, garantindo precisão matemática e evitando erros de arredondamento comuns em tipos de ponto flutuante.
4.  **Organização:** O projeto segue uma estrutura de pastas limpa, separando as classes de modelo em um diretório `Models`.
5.  **Robustez na Entrada:** O sistema implementa uma lógica flexível para aceitar diferentes formatos numéricos (ponto ou vírgula como separador decimal).

## Como Rodar o Projeto

1. Certifique-se de ter o **SDK do .NET 9** instalado.
2. Clone o repositório ou baixe os arquivos.
3. Abra o terminal na pasta raiz do projeto.
4. Execute o comando:
   ```bash
   dotnet run
   ```
   SE NÃO PEGAR RODA NO CRTL+F5

## Fluxo de Operação
1. **Menu Principal:** Gerenciado pela classe estática `Menu`.
2. **Pagamento com Cartão:** Solicita valor, número do cartão (16 dígitos) e possibilita parcelamento em até 12x (com juros de 3% a partir da 7ª parcela).
3. **Pagamento com Boleto:** Solicita valor e código de barras (47 dígitos).
4. **Resumo:** Exibe a confirmação da operação com os dados formatados.

## Evidências de Testes
<img width="410" height="120" alt="image" src="https://github.com/user-attachments/assets/8e2f0d14-dfde-4c69-af51-cdd5b84bc85c" />

<img width="486" height="234" alt="image" src="https://github.com/user-attachments/assets/5882c007-45a3-4305-b726-7979fa19ea29" />

