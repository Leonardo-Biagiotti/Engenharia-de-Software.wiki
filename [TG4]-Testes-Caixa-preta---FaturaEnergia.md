# Testes de Caixa-preta do método calcularFatura da classe Calculadora

|Caso de teste|Entrada 01 (mês)|Entrada 02 (valor)|Saída Esperada
| :---: | :---: | :---: | :---: | 
|CT01|Abril - 4|350|420|
|CT02|Junho - 6|150|162|
|CT03|Julho - 7|400|640|
|CT04|Setembro - 9|125|180|
|CT05|Dezembro - 12|575|460|
|CT06|Fevereiro - 2|200|144|

Faixa de meses
* Abril a Junho           multiplicadorTarifa = 1.5
* Julho a Setembro        multiplicadorTarifa = 2.0
* Outubro a Março         multiplicadorTarifa = 1.0

Consumo energia
* Consumo <300               descontoConsumo = 0.1
* Consumo >=300              descontoConsumo = 0.0  

Tarifa base
* double valorTarifaBase = 0.80;

Cálculo Fatura
* double mtOutValorFatura = (((valorTarifaBase * multiplicadorTarifa) * mtInValorMedicao) * (1 - descontoConsumo));