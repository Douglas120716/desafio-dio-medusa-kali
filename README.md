# Desafio DIO — Auditoria de senhas com Kali Linux e Medusa

**Projeto educacional | Cibersegurança | Documentação técnica**

## 1. Apresentação

Este projeto estuda como tentativas automatizadas de autenticação podem comprometer serviços com senhas fracas, reutilizadas ou sem controles adequados. O foco é compreender os conceitos, documentar uma metodologia de auditoria autorizada e propor medidas defensivas.

**Escopo real desta entrega:** documentação técnica, exemplos ilustrativos e plano de validação. Não foram executados testes práticos neste pacote, não foi configurado um laboratório virtual e não há resultados de autenticação observados. Essa limitação é registrada explicitamente para não confundir estudo teórico com evidência experimental.

A proposta segue a flexibilidade descrita no enunciado da DIO, que permite adaptar o desafio ou documentar em detalhes o aprendizado. A avaliação final e a aceitação da entrega dependem dos critérios da plataforma/instrutor.

## Observação sobre a execução dos testes práticos

Não consegui realizar os testes práticos deste desafio porque tive dificuldades para configurar um ambiente de laboratório adequado no meu computador. Como não consegui concluir essa preparação, optei por desenvolver a parte teórica e documental do projeto, estudando os conceitos, a metodologia de auditoria, os riscos envolvidos e as medidas de mitigação.

Dessa forma, este documento apresenta uma proposta de testes e exemplos ilustrativos, mas não afirma que os comandos foram executados ou que os resultados foram observados. Os resultados descritos como esperados são hipóteses para orientar uma futura validação prática.

Apesar dessa limitação, procurei documentar o conteúdo com clareza, priorizando o uso responsável das ferramentas, a segurança do ambiente e a prevenção de ataques relacionados a senhas.

Caso tenha acesso a um ambiente de laboratório adequado futuramente, poderei complementar o projeto com testes reais e evidências verificáveis.

## 2. Objetivos

- Explicar força bruta, password spraying e enumeração de usuários.
- Identificar os riscos de autenticação em FTP, formulários web e SMB.
- Apresentar um plano de laboratório seguro com Kali Linux, Medusa, Metasploitable 2 e DVWA.
- Relacionar achados possíveis a controles preventivos e de detecção.
- Produzir documentação que diferencie fatos, hipóteses e testes ainda não realizados.

## 3. Conceitos principais

### Força bruta
Método que testa diversas combinações de senha para uma conta ou serviço. O risco aumenta quando há senhas fracas, ausência de limitação de tentativas e monitoramento insuficiente.

### Password spraying
Técnica que testa uma pequena quantidade de senhas candidatas contra várias contas, em vez de testar muitas senhas contra uma única conta. Pode reduzir a chance de disparar bloqueios por conta, mas continua sendo atividade de alto risco que deve ser simulada somente em ambiente autorizado.

### Enumeração de usuários
Processo de identificar quais nomes de usuário parecem válidos. Respostas diferentes para usuários existentes e inexistentes podem facilitar essa descoberta.

### Medusa
Ferramenta de auditoria de autenticação que oferece módulos para testar serviços de rede. Os módulos e parâmetros disponíveis dependem da versão instalada. Antes de qualquer uso, deve-se consultar a ajuda da versão local e limitar os testes a sistemas próprios e autorizados.

## 4. Serviços em estudo

| Serviço/cenário | Risco a investigar | Evidência a registrar |
|---|---|---|
| FTP | Credenciais fracas e autenticação sem proteção adequada | Serviço identificado, configuração, resposta a credenciais de teste e logs |
| Formulário web / DVWA | Tentativas repetidas, mensagens reveladoras e ausência de limitação | Nível de segurança, comportamento de tentativa inválida, controles e logs |
| SMB | Senhas fracas, contas expostas e permissões inadequadas | Serviço/versão, política de autenticação, eventos de falha e permissões |
| Password spraying | Tentativas distribuídas contra várias contas | Contas de laboratório, quantidade limitada de tentativas, alertas e bloqueios |

A presença de uma porta aberta, por si só, não prova uma vulnerabilidade. A conclusão deve considerar configuração, versão, evidências e contexto.

## 5. Metodologia proposta para laboratório

O plano abaixo descreve como um teste poderia ser realizado por alguém com um laboratório autorizado; **não afirma que essas etapas foram executadas neste projeto**.

1. Preparar Kali Linux e uma máquina-alvo vulnerável em VirtualBox.
2. Colocar ambas em uma rede privada Host-only, sem expor o alvo à internet.
3. Registrar versões, endereços IP privados e escopo autorizado.
4. Identificar somente os serviços relevantes para a atividade.
5. Usar contas fictícias e uma lista pequena, preparada exclusivamente para o laboratório.
6. Limitar a taxa e o número de tentativas; interromper ao observar bloqueios ou efeitos inesperados.
7. Registrar resultados e logs sem incluir senhas reais.
8. Recomendar controles e, se possível, comparar o comportamento antes e depois das mitigações.

Não execute comandos contra endereços públicos, redes de terceiros ou contas reais.

## 6. Exemplos ilustrativos de comandos

Os comandos abaixo são referências para um laboratório autorizado. Substitua `IP_DO_ALVO` pelo endereço privado confirmado da máquina-alvo; não copie endereços arbitrários.

Identificar a interface e testar conectividade:
```bash
ip addr
ping -c 2 IP_DO_ALVO
```

Verificar somente as portas relevantes para o exercício:
```bash
nmap -sV -p 21,139,445 IP_DO_ALVO
```

Consultar a ajuda e os módulos da versão instalada do Medusa:
```bash
medusa -h
medusa -d
```

Exemplo didático de teste FTP com listas pequenas:
```bash
medusa -h IP_DO_ALVO -U wordlists/usuarios-lab.txt -P wordlists/senhas-lab.txt -M ftp -t 2 -f
```

Para SMB, confirme primeiro se o módulo apropriado está disponível na versão instalada. O nome do módulo pode variar:
```bash
medusa -h IP_DO_ALVO -U wordlists/usuarios-lab.txt -P wordlists/senhas-lab.txt -M smbnt -t 2 -f
```

Se o módulo não existir ou o comando falhar, registre a mensagem real e a versão; não declare o teste como bem-sucedido. Os exemplos não são instruções para testar sistemas fora do laboratório.

### DVWA
O comportamento do formulário varia conforme a versão e o nível de segurança. Use uma conta fictícia local, registre uma tentativa inválida e observe mensagens, atrasos, bloqueios e logs. A automação de formulários web não é necessariamente compatível com um módulo genérico do Medusa; documente a ferramenta e o método efetivamente utilizados na aula ou no laboratório.

## 7. Análise e resultados esperados — não observados

Como os testes não foram executados, a tabela abaixo contém hipóteses para orientar a análise, não resultados deste projeto.

| Situação hipotética | Possível impacto | O que verificar |
|---|---|---|
| Senha fraca aceita | Acesso não autorizado | Política de senha, MFA e logs |
| Tentativas ilimitadas | Maior probabilidade de descoberta | Limitação de taxa, atrasos e alertas |
| Respostas diferentes para usuários válidos/inválidos | Enumeração de contas | Uniformidade das mensagens e códigos de resposta |
| Muitas falhas em várias contas | Password spraying ou tentativa distribuída | Correlação de logs por conta, origem, serviço e horário |
| Serviço desnecessário exposto | Aumento da superfície de ataque | Necessidade do serviço e regras de firewall |

## 8. Medidas de mitigação

- Exigir senhas longas, únicas e bloqueio de senhas conhecidas como comprometidas.
- Ativar MFA, especialmente para acesso remoto e contas privilegiadas.
- Aplicar limitação de tentativas, atrasos progressivos e controles de bloqueio proporcionais.
- Evitar revelar se um usuário existe por meio de mensagens de erro diferentes.
- Desativar serviços desnecessários e restringir FTP/SMB por firewall e segmentação.
- Preferir protocolos seguros; FTP tradicional não protege credenciais em trânsito.
- Monitorar falhas por usuário, endereço de origem, serviço e janela de tempo.
- Alertar sobre padrões distribuídos que possam indicar password spraying.
- Manter sistemas atualizados e revisar contas padrão e permissões.

## 9. Limitações e transparência

- Nenhuma máquina virtual foi configurada ou executada como parte desta entrega.
- Nenhum comando foi executado contra FTP, SMB ou DVWA.
- Não há resultados experimentais, capturas de tela ou credenciais validadas.
- Os comandos são exemplos para um ambiente próprio e isolado; compatibilidade depende das versões instaladas.
- A aceitação da documentação sem execução prática depende da avaliação do instrutor/DIO.

Essas limitações são intencionais e declaradas. Não devem ser substituídas por resultados fictícios.

## 10. Conclusão

O estudo mostra que tentativas automatizadas de autenticação exploram principalmente senhas fracas, controles insuficientes e monitoramento deficiente. Uma auditoria responsável deve ter autorização, escopo limitado, evidências verificáveis e recomendações proporcionais. A prevenção combina senhas fortes, MFA, limitação de tentativas, redução da exposição de serviços e monitoramento centralizado.

## 11. Referências

- Kali Linux: https://www.kali.org/
- Medusa — documentação do projeto: http://www.foofus.net/jmk/medusa/medusa.html
- DVWA: https://github.com/digininja/DVWA
- Nmap Reference Guide: https://nmap.org/book/
- GitHub Markdown: https://docs.github.com/pt/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax

## 12. Entrega

1. Crie um repositório público chamado `desafio-dio-medusa-kali`.
2. Envie este conteúdo e as pastas complementares para a raiz do repositório.
3. Revise se o `README.md` aparece na página inicial.
4. Envie o link na plataforma DIO com uma descrição que reflita o escopo real.

### Descrição sugerida para a DIO
> Projeto educacional de documentação sobre auditoria de senhas com Kali Linux e Medusa. Apresenta os conceitos de força bruta e password spraying, cenários de FTP, SMB e DVWA, metodologia segura, hipóteses de análise e recomendações de mitigação. A entrega identifica explicitamente que os testes práticos não foram executados neste ambiente.
