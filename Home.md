# Anotações Gazebo Simulation  
**Comandos com o ign**
1. help - Mostra um texto de ajuda
2. fuel - Controla recursos das simulações
3. gazebo - Inicia o Gazebo
4. gui - Inicia interface gráfica
5. launch - Inicia uma simulação desejada
6. model - Mostra informações sobre os modelos
7. msg - Mostra informações sobre as mensagens
8. plugin - Mostra informações sobre os plugins
9. sdf - Utilidades para arquivos .SDF
10. topic  - Mostra informações sobre os tópicos
11. service - Mostra informações sobre os serviços
12. log - Grava ou mostra os tópicos
13. param - Lista, pega ou determina os parâmetros

# Exemplo dos carros
Comandos passo a passo para rodar um exemplo de dois carros andando em linha reta
1. ign gazebo levels.sdf --levels (iniciará o arquivo level.sdf)
2. abrir outro terminal para poder controlar os robôs
3. ign topic -t "/model/vehicle_blue/cmd_vel" -m ignition.msgs.Twist -p "linear: {x: 4.0}" (para andar com o carro azul)
4. ign topic -t "/model/vehicle_red/cmd_vel" -m ignition.msgs.Twist -p "linear: {x: 4.0}" (para andar com o carro vermelho)  
![image](https://github.com/user-attachments/assets/ace53062-6180-4b2f-9841-59d22728adb9)  


