Configuração de roteamento básico, por meio do Cisco IOS com conectividade ponta a ponta entre os dispositivos das LANs e o servidor remoto

**Tabela de Endereçamento:**

![Tabela de endereçamento](https://github.com/user-attachments/assets/69bad4c8-9742-476e-80ed-fc41833e3646)

**Topologia:**

![topologia](https://github.com/user-attachments/assets/18452e7b-455b-4a25-8830-b30d97741d9f)

**Configuração dos Pcs:**

![Pcs](https://github.com/user-attachments/assets/41add718-55c6-4f60-878e-6cf65585784b)
![5](https://github.com/user-attachments/assets/2d4ddc42-6ea8-44c8-a855-eb8d28b55664)
![6](https://github.com/user-attachments/assets/f24b10ef-6253-438b-95f9-b2a42268aaea)


**Configuração Roteador:**

![9](https://github.com/user-attachments/assets/96fd396c-b794-43ed-8f11-42272223ae1d)
![router](https://github.com/user-attachments/assets/1f44b168-8f1f-4058-b634-c52d114753f2)

Comandos utilizados:

**Router>enable**

**Router#conf t**

**Router#no ip domain lookup**

**Router(config)#hostname R1**

**R1(config)#interface gigabitEthernet 0/0**

**R1(config-if)#ip address 192.168.10.1 255.255.255.0**

**R1(config-if)#no shutdown**

**R1(config-if)#exit**

**R1(config)#interface gigabitEthernet 0/1**

**R1(config-if)#ip address 200.200.200.1 255.255.255.0**

**R1(config-if)#no shutdown**

**R1(config-if)#exit**

**R1(config)#exit**

**R1#copy running-config startup-config**

Show ip int brief> 

![15](https://github.com/user-attachments/assets/df961589-e4a8-4c29-8567-e3ed42443992)

**Configuração Servidor HTTPServer:**

![13](https://github.com/user-attachments/assets/055021d2-fb6b-4f33-a623-56b5d601f778)

![12](https://github.com/user-attachments/assets/1f05ce0a-3731-48ab-b6e5-1d8ea1d344cc)


Testes:

Teste de conectividade PCs-Servidor

![18](https://github.com/user-attachments/assets/cfee8d45-48b9-43d1-a001-c4d557795676)

Teste conectividade PC 02-03

![16](https://github.com/user-attachments/assets/223c31c0-8544-4db8-8d05-b86afe5b160b)

Teste de conectividade PC 03-02

![17](https://github.com/user-attachments/assets/26baf8c1-ce54-4b4e-9503-21807e62d45e)

Acesso ao IP do servidor HTTP via browser

![Capturar](https://github.com/user-attachments/assets/fcad5103-8475-4871-829f-6ab9a22226ca)


