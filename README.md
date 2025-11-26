# Simula-o-de-ataque-Brute-Force-com-Kali-e-Medusa
Simulação de ataque de brute force usando o Kali linux e o metasploitable 2 , criando um laboratorio seguro para a simulação.

1.Introdução

Este projeto foi desenvolvido como parte de um desafio prático envolvendo segurança ofensiva em ambiente controlado. O objetivo é compreender, documentar e refletir sobre:

*Técnicas de força bruta 
*Utilização da ferramenta Medusa, presente no Kali Linux
*Execução de testes seguros usando ambientes vulneráveis
*Medidas de mitigação e prevenção
*Documentação de processos técnicos em formato de portfólio

 OBS:Todos os testes foram realizados exclusivamente em laboratório controlado, com máquinas virtuais isoladas, conforme boas práticas de ética e segurança.

2.Arquitetura do Laboratório

O ambiente foi configurado utilizando VirtualBox, contendo duas VMs principais:

Máquina	Sistema	Função	Rede
Kali Linux	Kali 2024.x	Máquina atacantE auditoria	Host-only
Metasploitable 2	Linux Ubuntu	Máquina vulnerável para testes	Host-only

Além disso, foi utilizado opcionalmente o DVWA (Damn Vulnerable Web Application) dentro da VM Metasploitable.

 3.Ferramentas utilizadas
 Kali Linux:
Distribuição voltada para pentest.

 Medusa:
Ferramenta de Brute Force que automatiza tentativa de autenticação .

 Metasploitable 2:
Máquina vulnerável usada.

 DVWA:
Aplicação web vulnerável utilizada.

 Nmap:
Usado para reconhecer portas e serviços.

4.Reconhecimento inicial (Com Nmap)

Foi realizado um scan para identificar serviços expostos, como:

FTP (porta 21)
SSH (porta 22)
Telnet (porta 23)
SMB (porta 445)
Servidor Web (porta 80)

5.Cenários de Estudo 1

Abaixo estão documentadas as simulações realizadas:

5.Cenário 1 – Estudo sobre força bruta em FTP
 Objetivo

Entender como tentativas repetidas de autenticação podem ser usadas para descobrir credenciais fracas.

 Wordlist utilizada 
admin
password
123456
msfadmin
toor
welcome123
senha

 Processo:

Através do Kali, selecionou-se o serviço FTP como alvo.
Preparou-se uma lista de usuários simples contendo os nomes mais comuns do Metasploitable.
Usou-se Medusa em modo de auditoria, usando tentativas automáticas com a wordlist.
O sistema Metasploitable respondeu indicando quando uma combinação era válida.

Resultado esperado

A ferramenta eventualmente identifica credenciais padrão como msfadmin:msfadmin, comuns no Metasploitable.

 5.Cenário 2 – Estudo sobre força bruta em formulário web (DVWA)
 
 Objetivo
Compreender como aplicações web vulneráveis tratam tentativas repetidas de login.

  processo:
DVWA configurado em nível "Low".
Identificação do endpoint de login.
Automação de tentativas enviando parâmetros HTTP (usuário e senha).

O sistema retornou respostas diferentes para sucesso e falha, permitindo detectar login válido.

 Pseudocódigo da lógica usada
para cada senha na wordlist:
    enviar POST para /login.php com usuário fixo
    se resposta indicar sucesso:
        salvar credencial válida

5.Cenário 3 – Estudos sobre password spraying em SMB
 Objetivo:
Analisar riscos de senhas fracas quando o atacante tenta uma senha para vários usuários.

 Processo:
Enumerou-se usuários expostos por SMB (ex.: "anonymous", "guest").
Preparou-se uma única senha comum ("password123").
Testou-se a mesma senha em todos os usuários identificados.

 Resultado:
Foi possível observar que contas com senhas simples são facilmente comprometidas nesse cenário.

6. Medidas de Mitigação e Boas Práticas

Com base nos testes, algumas medidas importantes podem ser aplicadas em ambientes reais:

 Políticas de senha fortes:
*Exigir complexidade
*Impedir senhas padrão e fracas
*Bloqueios após tentativas consecutivas

 Limitar tentativas de login:
*Captchas
*Delays progressivos
*Bloqueio temporário por IP

Endurecimento de serviços:
*Desativar serviços desnecessários
*Restringir SMB
*Forçar uso de SFTP em vez de FTP

Monitoramento e alerta:
*Detecção de múltiplas tentativas de autenticação
*Logs centralizados

Acesso mínimo necessário:
*Princípio de privilégio mínimo
*Revisões periódicas de contas e permissões

 7. Reflexão e Aprendizado

Este projeto permitiu compreender:
*Como ataques de força bruta funcionam.
*Como ferramentas de auditoria podem auxiliar em testes de segurança dentro do laboratório.
*Por que senhas fracas e padronizadas representam riscos graves.
*A diferença entre força bruta tradicional, password spraying e ataques em formulários web.
*Além disso, reforçou a importância da ética no uso de ferramentas ofensivas.

8. Conclusão

O desafio demonstrou, de forma segura e controlada, como o Medusa atua em auditorias de autenticação e como ambientes vulneráveis são úteis para aprendizado prático.
Com base nos estudos, ficou claro que controles simples como senhas fortes e limitação de tentativas já são suficientes para mitigar a maioria dos ataques analisados.
