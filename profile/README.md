# Homelab

Bem-vindo à organização **davidcardoso-homelab**!  
Aqui você encontra um conjunto de repositórios para provisionar, monitorar e gerenciar um ambiente Kubernetes completo para homelab, utilizando práticas modernas de infraestrutura como código e GitOps.

## Visão Geral

Este projeto foi desenvolvido para facilitar a criação de um ambiente de laboratório doméstico (homelab) robusto, modular e facilmente reprodutível.  
A stack contempla desde a instalação do cluster Kubernetes até a configuração de serviços de mídia, DNS seguro, monitoramento e balanceamento de carga.

---

## Ordem Recomendada de Instalação

Para reproduzir o ambiente completo, siga a ordem abaixo:

> 🔒 **Os repositórios abaixo são privados.** Os links ficam como referência da estrutura do projeto; sem acesso, o GitHub mostra uma página 404.

1. [**k3s**](https://github.com/davidcardoso-homelab/k3s) 🔒  
	Provisionamento automatizado do cluster Kubernetes (k3s), scripts de instalação e configuração inicial.

2. [**monitoring**](https://github.com/davidcardoso-homelab/monitoring) 🔒  
	Stack de monitoramento baseada em kube-prometheus-stack (Prometheus, Grafana, Alertmanager), totalmente gerenciada via ArgoCD.

3. [**metallb**](https://github.com/davidcardoso-homelab/metallb) 🔒  
	Balanceador de carga de IPs para Kubernetes em ambientes bare-metal, permitindo exposição de serviços via LoadBalancer.

4. [**pihole-unbound**](https://github.com/davidcardoso-homelab/pihole-unbound) 🔒  
	Solução de DNS seguro e privado, combinando Pi-hole (bloqueio de anúncios) e Unbound (resolução recursiva).

5. [**databases**](https://github.com/davidcardoso-homelab/databases) 🔒  
	Provisionamento automatico de banco de dados dentro do cluster kubernetes.

6. [**media**](https://github.com/davidcardoso-homelab/media) 🔒  
	Central de mídia com Jellyfin, Sonarr, Radarr, qBittorrent, Bazarr, Prowlarr, pyLoad e Jellyseerr, todos orquestrados via Kubernetes.

7. [**kubernetes-dashboard**](https://github.com/davidcardoso-homelab/kubernetes-dashboard) 🔒  
	Interface web para visualizar e gerenciar o cluster com o [Headlamp](https://headlamp.dev/) (substituto do Kubernetes Dashboard, que foi arquivado).

8. [**ai**](https://github.com/davidcardoso-homelab/ai) 🔒  
	Agente de IA [Hermes Agent](https://hermes-agent.nousresearch.com/) (Nous Research) com dashboard web e bot no Telegram, rodando em sandbox isolado por NetworkPolicy.

9. [**home**](https://github.com/davidcardoso-homelab/home) 🔒  
	Automação residencial com [Home Assistant](https://www.home-assistant.io/): TVs, ares-condicionados, energia solar, rede, mídia e Alexa num só painel.

10. [**cpfl-fatura**](https://github.com/davidcardoso-homelab/cpfl-fatura) 🔒  
	Robô de uso pessoal que traz os dados da conta de energia (CPFL/RGE) para o Home Assistant: valor, vencimento, consumo e tarifa.

---

## Como Utilizar

Cada repositório possui um README detalhado com instruções de instalação, pré-requisitos e exemplos de configuração, disponível para quem tem acesso aos repositórios privados.  
Siga rigorosamente a ordem acima para garantir que todas as dependências estejam corretamente configuradas.

- **Pré-requisitos gerais:**  
  - Linux com permissões de sudo  
  - Git instalado  
  - Familiaridade básica com Kubernetes e kubectl

- **GitOps:**  
  Todos os componentes são gerenciados via [ArgoCD](https://argo-cd.readthedocs.io/), permitindo versionamento, automação e fácil replicação do ambiente.

---

## Suporte e Contribuição

- Dúvidas, sugestões ou interesse no projeto? Entre em contato pelo meu perfil no GitHub, [@davidcardoso01](https://github.com/davidcardoso01).
- Os repositórios são privados, então issues e contribuições ficam restritas a quem tem acesso.

---

> Desenvolvido e mantido por [David Rafael Cardoso](https://github.com/davidcardoso01)
