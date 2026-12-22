# Phishing para captura de senhas do Facebook

Documentação de laboratório voltada à compreensão conceitual de ataques de engenharia social, clonagem de páginas e defesas contra *phishing* em ambientes autorizados.

> **Aviso legal e ético:** Simulações de captura de credenciais devem ocorrer apenas em laboratório isolado e com autorização expressa. O uso indevido contra terceiros ou serviços reais é ilegal.

## Ferramentas
- Kali Linux
- `setoolkit` (Social-Engineer Toolkit)

## Fluxo conceitual (referência de laboratório)
O fluxo descrito em desafios acadêmicos envolve:
- Obtenção de privilégios administrativos (`sudo su`) e identificação do IP local (`ifconfig`).
- Seleção de vetores de engenharia social e coleta de credenciais no `setoolkit` (*Social-Engineering Attacks* -> *Web Site Attack Vectors* -> *Credential Harvester Attack Method* -> *Site Cloner*).
- Na prática atual, plataformas modernas aplicam proteções (como TLS/HSTS, tokens e scripts de defesa), fazendo com que clonagens diretas antigas frequentemente falhem ou percam eficácia.

## Resultados
- Resultado Esperado:
<img width="426" height="211" alt="image" src="https://github.com/user-attachments/assets/53fa89ad-d6bc-45cd-9e1e-6a5ba4a26f0a" />

- Em laboratórios antigos ou páginas estáticas sem mitigação, o fluxo demonstrava como formulários falsos expõem credenciais em texto claro.
- Em cenários atuais, o resultado esperado em testes defensivos é o bloqueio pelo navegador, falha na reprodução fiel do fluxo de autenticação e registro do evento em logs/alertas.

## Mitigações e defesa
- **Autenticação multifator (MFA / FIDO2 / WebAuthn):** impede o reuso simples de senha capturada fora do domínio legítimo.
- **Conscientização e verificação de URL:** checar domínio, certificados e gerenciadores de senhas (que não preenchem credenciais em clones).
- **Controles de rede e e-mail:** DNSSEC, SPF/DKIM/DMARC, filtragem web e monitoramento de anomalias de login.

Referências de contexto: [cibersecurity-desafio-phishing no GitHub](https://github.com/cassiano-dio/cibersecurity-desafio-phishing) e [artigo sobre SEToolkit e Facebook na DIO](https://www.dio.me/articles/sobre-o-setoolkit-e-o-facebook).
