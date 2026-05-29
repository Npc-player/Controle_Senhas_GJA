# 🏥 Sistema de Atendimento com Senhas - CASA CAI

Sistema web para controle de fila de atendimento, com emissão de senhas (normais/prioritárias), chamada por guichê, monitor em tempo real e síntese de voz feminina.

![Versão](https://img.shields.io/badge/version-1.0.0-blue)
![Licença](https://img.shields.io/badge/license-MIT-green)

## 📌 Funcionalidades

- **Emissão de senhas**  
  - Código automático (`N001` a `N999` / `P001` a `P999`) ou personalizado.  
  - Opção de nome do cliente (opcional).  
  - Emissão em lote (até 50 senhas).

- **Atendente**  
  - Chamar próxima senha (respeita prioridade).  
  - Repetir última senha chamada.  
  - Chamar senha específica por código.  
  - Voz feminina integrada (Web Speech API).  
  - Histórico de chamadas (clique para repetir).

- **Monitor**  
  - Exibe senha atual + guichê e nome do cliente (se houver).  
  - Últimas senhas chamadas (sem arredondamento).  
  - Atualização em tempo real.  
  - Beep e anúncio de nova senha com voz feminina.

- **Informações do sistema**  
  - Modal com versão, órgão responsável, desenvolvedor.  
  - Notas de lançamento.  
  - Verificação de atualizações via GitHub.

## 🚀 Como executar

### Pré‑requisitos
- Python 3.8 ou superior
- Pip (gerenciador de pacotes)

### Instalação

1. Clone o repositório:
   ```bash
   git clone https://github.com/nelson77carvalho/sistema-atendimento-cai.git
   cd sistema-atendimento-cai
   
