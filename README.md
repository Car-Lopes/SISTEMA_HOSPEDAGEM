<a href="https://fontmeme.com/fonts/dark-black-font/"><img src="https://fontmeme.com/permalink/250830/04b301e2a59272f7c1adcb2e61076bc5.png" alt="dark-black-font" border="0"></a>



## ✅ Descrição Geral

Este projeto implementa um sistema de hospedagem, que será usado para realizar uma reserva em um hotel:

O sistema calcula os valores dos métodos da classe Reserva, que precisará trazer a quantidade de hóspedes e o valor da diária, concedendo um desconto de 10% para caso a reserva seja para um período maior ou igual a 10 dias.

## Regras e validações
1. Não deve ser possível realizar uma reserva de uma suíte com capacidade menor do que a quantidade de hóspedes. Exemplo: Se é uma suíte capaz de hospedar 2 pessoas, então ao passar 3 hóspedes deverá retornar uma exception.
2. O método ObterQuantidadeHospedes da classe Reserva deverá retornar a quantidade total de hóspedes, enquanto que o método CalcularValorDiaria deverá retornar o valor da diária (Dias reservados x valor da diária).
3. Caso seja feita uma reserva igual ou maior que 10 dias, deverá ser concedido um desconto de 10% no valor da diária.


## 📄 Proposta

![Diagrama de classe Hotel](./images/diagrama_classe_hotel.png)


## 📦 Detalhamento das Classes em `models`

### Classe `Hospede`
- **Atributos:**
    - `Nome`: string — Nome do hóspede.
    - `Sobrenome`: string — Sobrenome do hóspede.
    - `Documento`: string — Documento de identificação.

- **Métodos:**
    - Construtor para inicializar os atributos do hóspede.

### Classe `Suite`
- **Atributos:**
    - `TipoSuite`: string — Tipo da suíte (ex: Standard, Luxo).
    - `Capacidade`: int — Quantidade máxima de hóspedes.
    - `ValorDiaria`: decimal — Valor da diária da suíte.

- **Métodos:**
    - Construtor para inicializar os atributos da suíte.

### Classe `Reserva`
- **Atributos:**
    - `Hospedes`: Lista de `Hospede` — Hóspedes incluídos na reserva.
    - `Suite`: `Suite` — Suíte reservada.
    - `DiasReservados`: int — Quantidade de dias da reserva.

- **Métodos:**
    - `CadastrarHospedes(List<Hospede>)`: Adiciona hóspedes à reserva, validando a capacidade da suíte.
    - `CadastrarSuite(Suite)`: Define a suíte da reserva.
    - `ObterQuantidadeHospedes()`: Retorna o número total de hóspedes.
    - `CalcularValorDiaria()`: Calcula o valor total da reserva, aplicando desconto de 10% para reservas de 10 dias ou mais.

Essas classes e métodos garantem o funcionamento das regras de negócio do sistema de hospedagem.


## 📄 Licença

Este projeto está licenciado sob a [Licença MIT](LICENSE).

