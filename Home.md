# 📖 Manual de Engenharia e Documentação Técnico-Operacional

Bem-vindo à documentação oficial do ecossistema **Autopro**. Este espaço funciona como o memorial descritivo das lógicas de programação desenvolvidas em Python, focadas na convergência OT/IT e Indústria 4.0.

---

## 🚀 Escopo dos Projetos

Os algoritmos contidos neste repositório visam simular rotinas de controle que tradicionalmente operam em nível de CLP (Tecnologia de Operação), preparando os dados para integração com sistemas de gestão e supervisão (Tecnologia da Informação).

### 📁 Arquivos e Memorial Descritivo

#### 1. `teste.py` — Monitoramento de Sensor de Pressão Analógico
* **Aplicação:** Supervisão de linhas hidráulicas e pneumáticas.
* **Lógica:** Implementação de limite de corte (Set-point) em 4.0 bar para geração de alarmes de processo e intertravamento de bomba.

#### 2. `monitor_robotic.py` — Intertravamento de Segurança de Célula Robotizada
* **Aplicação:** Proteção de ativos e segurança (Safety) em motores de braços robóticos.
* **Lógica:** Estrutura condicional multicritério para monitoramento térmico. Divide o status em regime ideal, alerta preventivo (com recomendação de abertura de O.S. no SAP) e corte de emergência por superaquecimento.

---

## 🛠️ Boas Práticas de Implementação
Para os próximos desenvolvedores ou avaliadores:
* Sempre documentar os novos scripts nesta Wiki.
* Manter o mapeamento das variáveis simuladas alinhado com a realidade dos sensores industriais de campo.
