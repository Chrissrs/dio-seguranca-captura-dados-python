# Desafio DIO: Análise e Proteção contra Malware de Captura de Dados

Nesse desafio da DIO foquei em entender a lógica por trás de malwares de captura de dados (como *keyloggers* e *infostealers*) e, principalmente, como identificar e bloquear esse tipo de comportamento na prática usando uma visão defensiva (Blue Team).

> Obs: esse repositório é apenas para estudo e documentação. Não tem nenhum código malicioso funcional aqui.

## Como esse tipo de malware costuma agir

Normalmente o fluxo segue quatro passos básicos:

1. **Execução:** a vítima abre algum arquivo ou script malicioso (vindo de phishing, anexo suspeito ou download não confiável).
2. **Coleta:** o código tenta monitorar o que é digitado, ler a área de transferência ou buscar arquivos sensíveis salvos no PC (tipo dados de navegador).
3. **Persistência:** cria alguma forma de continuar iniciando junto com o sistema, como tarefa agendada, chave no registro do Windows ou *cron* no Linux.
4. **Exfiltração:** envia o que foi coletado para fora, tentando se misturar no tráfego normal de rede (HTTP/HTTPS ou e-mail).

## Sinais para ficar de olho (Detecção)

- **Processos estranhos:** scripts Python (`python.exe` / `python3`) ou executáveis rodando em segundo plano sem janela, principalmente saindo de pastas temporárias (`/tmp`, `%TEMP%`, `AppData`).
- **Tráfego de saída suspeito:** conexões repetitivas saindo da máquina em intervalos regulares (*beaconing*) para IPs ou domínios desconhecidos.
- **Mudanças de inicialização:** criação ou alteração não autorizada de tarefas agendadas e chaves de inicialização automática (`Run` / `RunOnce`).
- **Monitoramento:** acompanhar logs do sistema, usar **Sysmon**, **EDR** ou centralizar eventos em um **SIEM** (como o Wazuh) ajuda bastante a ligar os pontos rápido.

## Como se proteger

- Não usar conta de administrador no dia a dia (princípio do menor privilégio).
- Ativar **MFA** nas contas importantes — mesmo se uma senha vazar, isso segura boa parte do estrago.
- Manter antivírus/EDR atualizado e prestar atenção em alertas de comportamento suspeito.
- Configurar firewall de saída para cortar conexões não autorizadas.
- Manter sistema e navegadores atualizados e evitar rodar scripts de origem duvidosa.

## Referências que usei

- [MITRE ATT&CK – Collection (TA0009)](https://attack.mitre.org/tactics/TA0009/)
- [MITRE ATT&CK – Exfiltration (TA0010)](https://attack.mitre.org/tactics/TA0010/)
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
