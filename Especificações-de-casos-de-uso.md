## 1. Gerenciamento de Usuários pelo Administrador Master
Resumo: O usuário master acessa o sistema de controle centralizado para gerenciar outros usuários e suas permissões.
Atores: Usuário master.
Pré-condições: O usuário master deve estar autenticado no sistema.
### Fluxo Principal:
1.	O usuário master faz login no sistema de controle.
2.	O sistema exibe a tela de gerenciamento de usuários.
3.	O usuário master cria, edita ou remove usuários conforme necessário.
4.	O sistema exibe mensagens de confirmação após cada operação.
5.	Todas as ações são registradas nos logs auditáveis.
### Fluxo Alternativo:
•	3a: Se o usuário master tenta editar permissões que violam políticas internas, o sistema mostra um aviso e impede a ação.
Pós-condições: O sistema atualiza a lista de usuários e registra as mudanças nos logs de auditoria.

## 2. Chamado de Elevador por Botão Externo
Resumo: Um hóspede chama o elevador usando a botoeira externa e seleciona o andar desejado.
Atores: Hóspede.
Pré-condições: O sistema deve estar funcionando e o botão deve estar acessível.
### Fluxo Principal:
1.	O hóspede pressiona o botão de chamada externa.
2.	O sistema reconhece a solicitação e envia um elevador disponível.
3.	O display externo do elevador mostra a direção e o andar atual.
4.	O elevador chega ao andar e abre as portas.
5.	O hóspede entra e seleciona o andar desejado na botoeira interna.
6.	O elevador inicia o movimento e atualiza o display interno com o andar atual e paradas previstas.
### Fluxo Alternativo:
•	2a: Se todos os elevadores estão ocupados, o sistema informa ao hóspede sobre o tempo estimado de chegada.
•	5a: Se o andar selecionado for VIP, o sistema solicita verificação de reconhecimento facial.
Pós-condições: O elevador transporta o hóspede ao andar selecionado.

## 3. Resposta a Emergências de Incêndio
Resumo: O sistema detecta uma emergência de incêndio e os elevadores devem retornar ao térreo.
Atores: Sistema de detecção de incêndio, usuários nos elevadores.
Pré-condições: Um evento de incêndio é detectado por sensores conectados ao sistema.
### Fluxo Principal:
1.	O sistema de detecção envia um sinal de emergência ao sistema de controle central.
2.	Todos os elevadores interrompem o movimento atual e exibem mensagens de emergência.
3.	Os elevadores retornam automaticamente ao térreo.
4.	As portas se abrem ao chegar no térreo, permitindo que os passageiros saiam.
5.	O sistema emite um alerta de evacuação para todos os andares.
### Fluxo Alternativo:
•	2a: Se o elevador estiver em manutenção, o sistema notifica a equipe técnica e indica aos usuários para evacuar usando as escadas de emergência.
Pós-condições: Todos os elevadores estão parados no térreo com as portas abertas.

## 4. Monitoramento de Carga Máxima e Bloqueio
Resumo: O sistema verifica o peso total dentro do elevador e, se a capacidade máxima for excedida, emite um aviso e bloqueia o movimento do elevador.
Atores: Hóspede, Sistema de Controle.
Pré-condições: O elevador deve estar em funcionamento e equipado com sensores de peso.
### Fluxo Principal:
1.	O hóspede entra no elevador e o sensor de carga monitora o peso.
2.	O sistema verifica continuamente o peso em tempo real.
3.	Se o peso total estiver dentro da capacidade, o elevador funciona normalmente.
4.	Se o peso exceder a capacidade máxima, o sistema emite um aviso sonoro e visual.
5.	O elevador bloqueia o movimento até que o peso seja reduzido a um nível aceitável.
### Fluxo Alternativo:
•	4a: Se o peso excedido não for reduzido após um certo tempo, o sistema envia uma notificação à central de comando para intervenção.
Pós-condições: O elevador permanece bloqueado até que a carga seja ajustada, e um log de aviso é registrado.

## 5. Controle de Acesso por Reconhecimento Facial para Andares VIP
Resumo: O sistema exige verificação de reconhecimento facial para permitir que um usuário selecione um andar VIP.
Atores: Hóspede, Sistema de Controle.
Pré-condições: O hóspede deve estar dentro do elevador e o sistema de reconhecimento facial deve estar ativo.
### Fluxo Principal:
1.	O hóspede entra no elevador e seleciona um andar VIP.
2.	O sistema solicita que o hóspede se posicione para a verificação facial.
3.	A câmera captura a imagem e o sistema compara com a base de dados de usuários autorizados.
4.	Se a verificação for bem-sucedida, o elevador inicia o movimento para o andar VIP.
5.	O display interno mostra que o acesso foi concedido.
### Fluxo Alternativo:
•	3a: Se a verificação falhar, o sistema emite um aviso e impede a seleção do andar VIP.
•	3b: Se a câmera não conseguir capturar a imagem, uma notificação é enviada à central de comando para assistência.
Pós-condições: O acesso ao andar VIP é concedido ou negado, e o evento é registrado em logs auditáveis.

## 6. Exibição de Informações de Login
Resumo: O sistema exibe a data e hora do último login dos controladores ao serem autenticados.
Atores: Usuário master, outros controladores.
Pré-condições: O usuário deve ter feito login no sistema de controle central.
### Fluxo Principal:
1.	O usuário master ou outro controlador faz login no sistema.
2.	O sistema autentica o usuário e exibe a tela inicial.
3.	A data e hora do último login do usuário são exibidas de forma destacada na interface.
4.	O sistema registra o novo login e atualiza as informações de auditoria.
### Fluxo Alternativo:
•	2a: Se houver uma falha de autenticação, o sistema exibe uma mensagem de erro e registra a tentativa malsucedida.
•	3a: Se a exibição das informações de login não for carregada por alguma falha, o sistema notifica a central de suporte.
Pós-condições: O usuário visualiza as informações do último login e o novo login é registrado com sucesso.
