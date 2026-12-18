<div align="center">

# AEGIS Desktop

**Personal firewall and process monitor for Windows**

Rust · Win32 · Windows Filtering Platform · Local AI

[English](#english) &nbsp; / &nbsp; [Português](#português) &nbsp; / &nbsp; [Screenshots · Galeria](#screenshots--galeria)

</div>

> **Closed source · Portfolio only**  
> AEGIS is a closed-source project. Its source code is not distributed. This repository contains only documentation and screenshots.
>
> **Código fechado · Apenas para portfólio**  
> O AEGIS é um projeto de código fechado. O código-fonte não é distribuído. Este repositório contém apenas documentação e capturas de tela.

![AEGIS live monitor showing running processes, CPU, memory, GPU, upload and download rates over two minutes](images/monitor.png)

## English

I built AEGIS to answer two questions from the same window. **Which program is using my connection? What should it be allowed to reach?**

When traffic spikes, sort by download rate and freeze the table. Background collection continues while you check the executable, its signature and the remote address. You can block outbound access and leave the process running, or end the selected instance.

### From a blocked connection to a rule

In **Block and ask**, Windows blocks an unfamiliar connection first. A tray alert shows the executable path, direction, protocol, address and port. Allowing a single destination lets the program retry without granting it access everywhere. An application-wide decision applies to that executable path in both directions.

| Access mode | What happens to new connections |
| --- | --- |
| Allow all | AEGIS allows traffic by default. Independent Windows and organizational restrictions can still apply. |
| Block and ask · default | AEGIS remembers allow and block decisions, groups repeat attempts and lets you defer a decision while the connection stays blocked. |
| Block all | AEGIS blocks incoming and outgoing connections and keeps saved decisions for when you switch back. |

### Inside the desktop app

| Area | Capabilities |
| --- | --- |
| Live monitor | Search and filter processes by name or type. Compare PID, CPU, RAM, GPU, send and receive rates, and remote peers. Track TCP and UDP over IPv4 and IPv6. |
| Process inspection | Review the parent process, services, loaded modules, file path, SHA-256 hash and Authenticode signature when available. |
| Firewall | Block inbound or outbound traffic independently, remove blocks, search saved decisions and return a rule to ask mode. Review recent denials and decision history. |
| Network tools | Manage boot-time port filters, test outbound blocking with a temporary rule and open Windows firewall, process and connection tools. |
| Reports and local AI | Compare usage by application from one hour to one month. Run manual or scheduled reviews with a local GGUF model through llama.cpp and NVIDIA CUDA. AI provides context. The user decides which rules change. |
| Recovery | Save named snapshots of local rules, profile policies, access decisions and AEGIS boot filters. Daily backups cover 30 days. AEGIS saves another snapshot before restoring. |
| Desktop | Start at sign-in, receive alerts in the tray, switch themes, edit ten colors and import or export a palette. |

### Why Rust and Win32?

The Rust core reads Windows network events through ETW and uses the Windows Filtering Platform for access control. A native Win32 interface keeps the monitor independent of a browser runtime. Rust’s ownership checks help manage data shared between background collection and the interface. The monitor and technical inspection work without loading an AI model.

Traffic attribution depends on capture permissions. Windows audit settings determine which past events are available. Administrative actions may require elevation.

## Screenshots · Galeria

### Connection alert · Alerta de conexão

<!-- alert -->

**One destination or the whole app?** The alert keeps that choice visible alongside local analysis.  
**Um destino ou o aplicativo inteiro?** O alerta oferece as duas opções e permite consultar a IA local antes de decidir.

### Firewall recovery · Restauração do firewall

![Firewall restore points with controls to create a named restore point or recover a selected policy](images/restore.png)

**Daily backups** run at 03:00 local time, even with the dashboard closed.  
**Os backups diários** rodam às 3h no horário local, mesmo com o painel fechado.

| Network tools · Ferramentas | Themes · Aparência |
| --- | --- |
| ![Boot filters and Windows utilities](images/tools.png) | ![Palette editor with theme import and export](images/appearance.png) |

## Português

Criei o AEGIS para responder a duas perguntas na mesma janela. **Qual programa está usando minha conexão? A quais destinos ele deve ter acesso?**

Quando o tráfego dispara, ordene a lista por recebimento e congele os valores na tela. A coleta continua enquanto você confere o executável, a assinatura e o endereço remoto. Dá para bloquear a saída e manter o programa aberto ou encerrar a instância selecionada.

### Do alerta à regra

No modo **Bloquear e perguntar**, o Windows bloqueia a tentativa desconhecida antes de exibir o alerta. A notificação mostra caminho do executável, direção, protocolo, endereço e porta. Liberar só aquele destino permite que o programa tente novamente. A decisão para o aplicativo inteiro vale para o caminho do executável nos dois sentidos.

| Política | O que acontece com as novas conexões |
| --- | --- |
| Permitir tudo | O AEGIS permite o tráfego por padrão. Restrições independentes do Windows ou da organização ainda podem valer. |
| Bloquear e perguntar · padrão | O AEGIS salva permissões e bloqueios, agrupa tentativas repetidas e mantém a conexão bloqueada se você decidir depois. |
| Bloquear tudo | O AEGIS bloqueia entrada e saída e preserva as decisões para quando você voltar ao modo de pergunta. |

### Recursos do aplicativo

| Área | Funcionalidades |
| --- | --- |
| Monitor ao vivo | Busca por nome, filtro por tipo e ordenação por coluna. Exibe PID, CPU, RAM, GPU, envio, recebimento e endereço remoto. Acompanha TCP e UDP em IPv4 e IPv6. |
| Inspeção | Mostra processo pai, serviços, módulos carregados, caminho do arquivo, hash SHA-256 e assinatura Authenticode quando disponíveis. |
| Firewall | Bloqueia entrada e saída separadamente, remove bloqueios e permite pesquisar decisões ou voltar a perguntar. Exibe recusas recentes e histórico de decisões. |
| Ferramentas | Gerencia filtros de porta na inicialização, testa o bloqueio de saída com uma regra temporária e abre os utilitários do Windows para regras, processos e conexões. |
| Relatórios e IA local | Compara o uso por aplicativo em períodos de uma hora a um mês. A análise manual ou agendada usa um modelo GGUF local via llama.cpp e NVIDIA CUDA. O usuário decide quais regras alterar. |
| Restauração | Salva regras locais, políticas de perfil, decisões de acesso e filtros de inicialização do AEGIS. Mantém 30 dias de backups automáticos, aceita pontos manuais com nome e cria outro ponto antes de restaurar. |
| Área de trabalho | Inicia com o Windows, exibe alertas na bandeja e permite trocar temas, editar dez cores, importar e exportar paletas. |

### Por que Rust e Win32?

O núcleo em Rust acompanha eventos de rede do Windows via ETW e usa a Windows Filtering Platform para controlar o acesso. A interface nativa Win32 dispensa um navegador embutido. As verificações de propriedade do Rust ajudam a gerenciar os dados compartilhados entre a coleta em segundo plano e a interface. O monitor e a inspeção técnica funcionam mesmo sem carregar um modelo de IA.

A identificação do tráfego depende das permissões de captura. A auditoria do Windows determina quais eventos anteriores estão disponíveis. Algumas ações exigem privilégios de administrador.

---

**[Alex Wintersky](https://github.com/AlexWintersky)** · Portfolio showcase · Demonstração de portfólio  
Source code and binaries remain private. Código-fonte e executáveis permanecem privados.

