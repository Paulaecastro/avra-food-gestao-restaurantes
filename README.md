<p align="center">
  <img src="assets/logo-avra-food.png" alt="Logo Avra Food" width="220" />
</p>

# Avra Food — Sistema de Gestão Comercial para Restaurantes

Projeto acadêmico de **Modelagem de Sistemas e Gestão Comercial** desenvolvido pelo **Grupo Abra** para o cliente **Grupo Ravalanche de Sabor S.A.** (IFSP — Análise e Desenvolvimento de Sistemas, 3º Semestre).

O objetivo do projeto é automatizar, centralizar e integrar os processos internos de um restaurante — conectando o atendimento no salão, a produção na cozinha (KDS), o controle de estoque e o fechamento financeiro no caixa — por meio da especificação do **Termo de Abertura do Projeto (TAP)**, **Diagramas UML** e **Protótipos de Interface**.

---

## Escopo do MVP (7 Módulos)

1. **Autenticação:** controle de acesso por perfis (`Admin`, `Garçom`, `Caixa`).
2. **Cadastros Base:** gestão de Produtos, Categorias, Mesas, Funcionários e Clientes.
3. **Comandas (Core):** abertura e gestão de pedidos por mesa.
4. **Cozinha (KDS):** monitor de preparo com status visual (*Em preparo*, *Pronto*, *Entregue*).
5. **Caixa:** cálculo, pagamento, encerramento de comandas e fechamento de caixa.
6. **Estoque:** baixa unitária automática no momento da venda.
7. **Dashboard:** painel com indicadores-chave e acompanhamento gerencial.

---

## Estrutura do Repositório

```text
├── assets/
│   ├── logo-avra-food.png
│   └── logo-cliente.png
├── docs/
│   └── Projeto-de-Gestao-Comercial-Grupo-Ravalanche-de-Sabor.pptx
├── diagramas/
│   ├── atividades/     # Diagramas de Atividades (UC01 a UC07)
│   ├── estados/        # Diagramas de Transição de Estados (DTE)
│   ├── pacotes/        # Diagrama de Pacotes
│   └── sequencia/      # Diagramas de Sequência
├── prototipos/         # Telas e protótipos de interface (PNG)
├── .gitignore
└── README.md
```

---

## Diagramas UML (`.uxf`)

Os diagramas foram modelados no **UMLet** (`.uxf`) e podem ser abertos com o software [UMLet](https://www.umlet.com/) ou pela versão web [UMLetino](https://www.umletino.com/).

### Diagramas de Atividades (`diagramas/atividades/`)
| Caso de Uso | Arquivo | Fluxo Modelado |
| :--- | :--- | :--- |
| **UC01** | `fluxoatividadeUC01.uxf` | Autenticação / Login de funcionários |
| **UC02** | `fluxoatividadeUC02.uxf` | Acesso ao cardápio digital pelo cliente |
| **UC03** | `fluxoatividadeUC03.uxf` | Gestão de comanda pelo garçom |
| **UC04** | `fluxoatividadeUC04.uxf` | Monitoramento da fila de preparo na cozinha (KDS) |
| **UC05** | `fluxoatividadeUC05.uxf` | Operação do módulo de caixa |
| **UC06** | `fluxoatividadeUC06.uxf` | Consulta ao dashboard e relatórios (Administrador) |
| **UC07** | `fluxoatividadeUC07.uxf` | Baixa automática de estoque ao detectar comanda paga |

### Diagramas de Sequência (`diagramas/sequencia/`)
- `diagramasequencia_consultar_dashboard.uxf`
- `diagramasequencia_encerrar_comanda.uxf`
- `diagramasequencia_gerenciar_fila_de_preparo.uxf`
- `diagramasequencia_manter_cliente.uxf`
- `diagramasequencia_manter_comanda.uxf`
- `diagramasequencia_manter_estoque.uxf`
- `diagramasequencia_manter_usuario.uxf`

### Diagramas de Transição de Estados (`diagramas/estados/`)
- `DTE_Comanda.uxf`
- `DTE_ItemComanda.uxf`
- `DTE_Mesa.uxf`
- `DTE_Pagamento.uxf`
- `DTE_Sessao.uxf`
- `DTE_Usuario.uxf`

### Diagrama de Pacotes (`diagramas/pacotes/`)
- `diagrama_de_pacotes_cliente.uxf`

---

## Protótipos de Interface

| Login | Dashboard |
| :---: | :---: |
| ![Login](prototipos/interface-login.png) | ![Dashboard](prototipos/dashboard.png) |

| Caixa (PDV) | Fechamento de Caixa |
| :---: | :---: |
| ![Caixa PDV](prototipos/caixa-pdv.png) | ![Fechamento de Caixa](prototipos/fechamento-de-caixa.png) |

| Cozinha (KDS / PDV) | Cardápio Digital |
| :---: | :---: |
| ![Cozinha PDV](prototipos/cozinha-pdv.png) | ![Cardápio Digital](prototipos/cardapio-digital.png) |

| Mesas | Clientes |
| :---: | :---: |
| ![Mesas](prototipos/mesas.png) | ![Clientes](prototipos/clientes.png) |

| Estoque | Usuários |
| :---: | :---: |
| ![Estoque](prototipos/estoque.png) | ![Usuários](prototipos/usuarios.png) |

---

## Documentação de Projeto (`docs/`)

- [Termo de Abertura do Projeto (TAP) — Apresentação (.pptx)](docs/Projeto-de-Gestao-Comercial-Grupo-Ravalanche-de-Sabor.pptx): visão geral, escopo do MVP, premissas e exclusões, cronograma de alto nível, custos estimados e matriz de riscos.

---

<p align="center">
  <img src="assets/logo-cliente.png" alt="Logo Cliente - Grupo Ravalanche de Sabor" width="160" />
  <br />
  <sub>Desenvolvido por <strong>Grupo Abra</strong> — Projeto Acadêmico IFSP (ADS)</sub>
</p>
