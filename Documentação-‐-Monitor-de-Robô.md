# 🤖 Memorial Técnico: Monitoramento de Célula Robotizada

Este documento apresenta a especificação técnica da lógica de intertravamento térmico e segurança implementada no script `monitor_robotic.py`.

---

## 📊 Matriz de Causa e Efeito (Lógica de Decisão)

A tabela abaixo descreve o comportamento do algoritmo Python com base nos sinais analógicos recebidos do sensor de temperatura do motor:

| Faixa de Temperatura | Status do Sistema | Ação Executada pelo Código | Impacto na Linha de Produção |
| :--- | :--- | :--- | :--- |
| **Menor que 70°C** | 🟢 Ideal | Emite mensagem de operação normal | Linha operando em ciclo automático estável |
| **De 70°C até 90°C** | 🟡 Atenção | Dispara alerta preventivo e solicita O.S. no SAP | Operação continua; manutenção programada |
| **Maior que 90°C** | 🔴 Crítico | Ativa Intertravamento de Segurança (Safety) | **STOP IMEDIATO** do robô; alarme no painel |

---

## 🔌 Mapeamento de Variáveis e Integração OT/IT

Para garantir a convergência entre o chão de fábrica (Automação) e os sistemas de TI, as variáveis do script foram estruturadas seguindo o padrão de nomenclatura industrial:

* **`temperatura_motor`**: Variável do tipo *Float* (Ponto Flutuante) que simula a leitura de uma entrada analógica vinda de um sensor PT100 ou Termopar via protocolo OPC UA.
* **Módulo SAP PM**: Interface simulada via strings de saída para abertura automática de Ordens de Serviço baseadas em condições de desgaste (Manutenção Preditiva/Preventiva).

---
*Documentação desenvolvida em conformidade com as boas práticas de Indústria 4.0.*
