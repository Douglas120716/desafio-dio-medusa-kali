# Metodologia proposta para auditoria autorizada

## Escopo e autorização
Realizar testes somente em sistemas próprios ou com autorização explícita. Para o laboratório previsto, utilizar Kali Linux e uma máquina-alvo vulnerável, conectados à mesma rede Host-only do VirtualBox. Não utilizar Bridge nem expor o alvo à internet.

## Preparação
Registrar data, versões das ferramentas, IPs privados, serviços autorizados e objetivo de cada teste. Utilizar somente contas fictícias e listas pequenas criadas para o laboratório.

## Identificação
Confirmar o IP privado da máquina-alvo e verificar apenas as portas necessárias para o exercício. Uma porta aberta não comprova, sozinha, que há uma vulnerabilidade.

## Execução controlada
- Manter taxa baixa e quantidade limitada de tentativas.
- Interromper se houver bloqueio, instabilidade ou impacto inesperado.
- Não testar contas reais ou reutilizar credenciais pessoais.
- Confirmar os módulos suportados pela versão instalada do Medusa.
- Para DVWA, registrar versão, nível de segurança e comportamento observado; não presumir que qualquer formulário seja compatível com Medusa.

## Evidências
Guardar capturas feitas pelo próprio estudante, comandos utilizados, mensagens relevantes e logs. Remover segredos e dados pessoais. Identificar cada evidência com data, contexto e legenda.

## Status desta entrega
A metodologia está documentada como plano. Nenhum teste foi executado para produzir este pacote.
