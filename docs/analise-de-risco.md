# Análise de risco: autenticação e tentativas automatizadas

## Escala qualitativa
- **Impacto:** baixo, médio ou alto, conforme o acesso que uma conta comprometida permitiria.
- **Probabilidade:** baixa, média ou alta, considerando força das senhas, exposição do serviço e controles existentes.
- A classificação abaixo é preliminar e hipotética; precisa ser validada com evidências do ambiente.

| Cenário | Risco potencial | Impacto potencial | Controle prioritário |
|---|---|---|---|
| Conta com senha fraca | Acesso indevido | Alto, conforme privilégios | Senha forte e MFA |
| Ausência de limitação de tentativas | Tentativas automatizadas em escala | Médio/alto | Rate limiting, atrasos e alertas |
| Mensagens que revelam usuários válidos | Enumeração de contas | Médio | Respostas uniformes e monitoramento |
| SMB acessível sem necessidade | Maior superfície de ataque | Alto em redes expostas | Firewall, segmentação e desativação quando dispensável |
| FTP tradicional usado com credenciais | Exposição de credenciais em trânsito | Alto em redes não confiáveis | Substituir por protocolo seguro |

## Como validar
Para cada cenário, registrar evidência observada, configuração, logs e justificativa da classificação. Não tratar riscos hipotéticos como achados confirmados.
