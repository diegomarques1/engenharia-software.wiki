- Diego Souza Lima Marques - TIA: 32039921
- Lucas de Camargo Gonçalves - TIA: 32074964

# TG3 – Modelagem de análise

-> Diagrama de classes:

![ScreenShot](https://github.com/diegomarques1/engenharia-software/blob/main/TG3%20-%20Diagrama%20de%20classes%20-%20V8.drawio.png)

Observações:

- Utilizamos herança para especializar as classes de Paciente e Profissional. Isso porque, ao montar o diagrama, percebemos que muitas operações e atributos eram comuns entre ambas as classes.
- Consideramos que o paciente só pode realizar uma consulta por vez (ou nenhuma). De maneira similar, uma consulta tal só pode marcada por um mesmo paciente, e não por vários (para uma mesma consulta).
- Também consideramos que um conteúdo só pode ser promovido por um autor (profissional), e não em colaboração - só porque achamos mais natural deste modo.

-> Diagrama de caso de uso: 

![ScreenShot](https://github.com/diegomarques1/engenharia-software/blob/main/TG3%20-%20Diagrama%20de%20caso%20de%20uso%20-%20V3.drawio.png)

Observações:

- Devido à quantidade de requisitos que colocamos, acabamos não colocando casos de uso muitos específicos, e sim os que fazem mais sentido, visto que a modelagem em questão está no nível de análise.
- No contexto deste sistema, "consulta" significa qualquer tipo de comunicação estabelecida entre o profissional e o paciente, seja uma sessão de terapia, seja um atendimento via chat, etc.
- No caso de um paciente marcar uma consulta, o sistema atualiza automaticamente o horário na agenda do profissional. Porém, o profissional também pode fazer essa operação, sinalizando dias em que não estará disponível, horários em que não vai poder atender, desmarcar/reagendar consultas, etc. Por isso, também colocamos um caso de uso 'Atualizar Agenda' para o profissional.

-> Especificação de caso de uso:

- Caso de uso: Marcar Consulta

![ScreenShot](https://github.com/diegomarques1/engenharia-software/blob/main/TG3%20-%20Especifica%C3%A7%C3%A3o%20do%20caso%20de%20uso%20-%20Marcar%20Consulta.png)

Observações:

- Não colocamos a parte de login inicial visto que está evidenciado como ponto de inclusão na especificação.
- Recomendamos abrir a imagem em outra guia e dar zoom manualmente para melhor observação.

-> Diagrama de sequência:

![ScreenShot](https://github.com/diegomarques1/engenharia-software/blob/main/TG3%20-%20Diagrama%20de%20sequ%C3%AAncia%20-%20V2.drawio.png)

Observações:

- No fluxo alternativo de "Horário Indisponível", colocamos para o usuário reentrar com um novo horário. Porém, acreditamos que fica subentendido que, ao digitar outro horário, ele volta para antes do fluxo alternativo.
- De acordo com a especificação, o caso de uso acaba após as informações sobre a consulta serem exibidas ao paciente. No entanto, também adicionamos a confirmação por parte do profissional.
- Recomendamos abrir a imagem em outra guia e dar zoom manualmente para melhor observação.