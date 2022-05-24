- Diego Souza Lima Marques - TIA: 32039921
- Lucas de Camargo Gonçalves - TIA: 32074964

# TG4 - Teste

- Utilizamos a técnica caixa-preta de análise de valor-limite para testar o método calcularFatura do projeto.
- Aplicamos análise de valor-limite para um valor constante de medição sem desconto (400) e com desconto (200).
- Demonstraremos o processo até a chegada da tabela com os testes, que está localizada ao final dessa página da Wiki.

## Análise de valor-limite

- Lógica utilizada: 

valor < 1 -- inválido

1 - 3 -- 1.0 de multiplicadorTarifa

4 - 6 -- 1.5 de multiplicadorTarifa

7 - 9 -- 2.0 de multiplicadorTarifa

10 - 12 -- 1.0 de multiplicadorTarifa

valor > 12 -- inválido

- As entradas não podem ser menor que 1 ou maior que 12. No entanto, não precisamos testar valores como 0 e 13, visto que o mês foi obtido por meio do método LocalDate.now(), sendo impossível os ter como entrada. Por isso, não os colocamos nos testes, até porque nem há tratamento no código para tal.

Conta: 

valorFatura = tarifaBase * multiplicadorTarifa * valorMedicao * (1 - desconto)

Exemplos:

- mês 1; medição = 400

0.8 * 1.0 * 400 * (1 - 0) -> valorFatura = 320

- mês 5; medição = 200

0.8 * 1.5 * 200 * (1 - 0.1) -> valorFatura = 216

## Tabela final realizada
![ScreenShot](https://github.com/diegomarques1/engenharia-software/blob/main/TG4%20-%20Teste%20-%20An%C3%A1lise-de-valor-limite%20-%20v2.png)