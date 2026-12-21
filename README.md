# Simulando Malwares em Python — Keylogger e Ransomware
 
> Projeto desenvolvido como parte do desafio de Cyber Security (DIO), com foco em **compreensão conceitual e defesa**.
 
 
## 🎯 Objetivo do desafio
 
Compreender, na prática e de forma segura, como duas ameaças digitais comuns funcionam:
 
- **Ransomware**: sequestro de arquivos por criptografia, seguido de pedido de resgate.
- **Keylogger**: captura de teclas digitadas, usada para roubo de credenciais e dados sensíveis.
 
E, a partir disso, refletir sobre como detectar, mitigar e se proteger dessas ameaças.
 
## 📁 Estrutura sugerida do repositório
 
```
projeto-malware-edu/
├── README.md
├── relatorio-malware-educacional.pdf
├── Ransomware/
│   └── ransoware.py
│   └── descriptografar.py
├── Keylogger/
│   └── keylogger.pyw
│   └── keylogger_email.py
```
 
 
## 🔐 Ransomware — como funciona
 
Um ransomware simulado típico, em ambiente de laboratório isolado, segue este fluxo:
 
1. **Geração de uma chave simétrica** (ex.: biblioteca `cryptography`, classe `Fernet`), guardada separadamente da máquina "vítima".
2. **Varredura de uma pasta de teste** contendo arquivos fictícios.
3. **Criptografia** de cada arquivo com a chave gerada, substituindo o conteúdo original.
4. **Exibição de uma mensagem de "resgate"**, explicando (na simulação) que os arquivos foram bloqueados.
5. **Descriptografia** de volta ao estado original, usando a mesma chave, para fechar o ciclo do experimento.
 
### O que isso explora na prática
 
- Ausência de backups atualizados e isolados (offline ou imutáveis).
- Usuários com permissão de escrita em excesso (ex.: pastas compartilhadas sem controle de acesso).
- Falta de segmentação de rede, que permite ao ransomware real se propagar lateralmente.
- Engenharia social (phishing) como vetor de entrada inicial, mais do que uma falha técnica isolada.
 
## ⌨️ Keylogger — como funciona
 
Um keylogger simulado, no contexto do curso, normalmente envolve:
 
1. **Interceptação de eventos de teclado** no nível do sistema operacional (bibliotecas como `pynput` fazem isso de forma simplificada).
2. **Registro das teclas** em um buffer ou arquivo local.
3. **Encaminhamento periódico** desses dados para fora da máquina (por e-mail, por exemplo), o que caracteriza a etapa de **exfiltração**.
 
### O que isso explora na prática
 
- Falta de controle sobre o que é instalado na máquina (ausência de EDR/antivírus comportamental).
- Usuários executando arquivos de fontes não verificadas.
- Falta de monitoramento de tráfego de saída (um processo comum não deveria estar enviando e-mails via SMTP, por exemplo).
- Credenciais de e-mail/SMTP gravadas em texto puro no próprio código — um problema de segurança por si só, independente do keylogger.
 
 
## 🛡️ Reflexão sobre defesa e prevenção
 
| Ameaça | Medidas de defesa |
|---|---|
| Ransomware | Backups 3-2-1 (três cópias, duas mídias, uma offline/imutável); segmentação de rede; least privilege; EDR com detecção comportamental; patch management |
| Keylogger | Antivírus com proteção comportamental; controle de aplicação (allowlisting); monitoramento de tráfego de saída (DLP/firewall); autenticação multifator (reduz o impacto de uma senha capturada) |
| Geral | Conscientização do usuário (phishing é o vetor mais comum de entrada); sandboxing para analisar arquivos suspeitos antes de execução; princípio do menor privilégio |
 
## 📚 Referências usadas no curso
 
- [Python – Documentação Oficial](https://docs.python.org/3/)
- [Cryptography (Fernet)](https://cryptography.io/)
- [pynput – Biblioteca de Captura de Teclado](https://pypi.org/project/pynput/)
- [smtplib – Envio de E-mails com Python](https://docs.python.org/3/library/smtplib.html)
 
## 📄 Relatório completo
 
Veja o relatório em PDF em `docs/relatorio-malware-educacional.pdf` para a versão completa desta reflexão, formatada para entrega.
