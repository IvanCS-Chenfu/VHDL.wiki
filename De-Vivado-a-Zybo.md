## 1.
## 2. Añadir las Constraints
![image](https://github.com/user-attachments/assets/dbcd6e35-cd99-4778-85c8-5fdffc187360)

![image](https://github.com/user-attachments/assets/f3bda174-66ce-4766-a9b7-a5474d02a51e)

![image](https://github.com/user-attachments/assets/94262e07-6670-4e2c-8c41-3252b98af760)

Los códgios que vamos a comentar se encuentran en [este directorio](https://github.com/IvanCS-Chenfu/VHDL/tree/main/Vivado%20a%20Zybo/Constraints) y son archivos .xdc. 

En nuestra entidad, la señal de reloj tendrá un nombre parecido a ```clk```. Si queremos utilizar el reloj de nuestra Zybo, deberemos poner el nombre de dicha señal en este código.
```xdc
##Clock signal
set_property -dict { PACKAGE_PIN K17   IOSTANDARD LVCMOS33 } [get_ports { clk }]; #IO_L12P_T1_MRCC_35 Sch=sysclk
create_clock -add -name sys_clk_pin -period 8.00 -waveform {0 4} [get_ports { clk }];
```

En nuestra entidad, tendremos entradas y salidas. Tanto como las entradas como para las salidas podemos utilizar todos los puertos que nos da la Zybo-z7

```xdc

##Switches
set_property -dict { PACKAGE_PIN G15   IOSTANDARD LVCMOS33 } [get_ports { control[0] }];
set_property -dict { PACKAGE_PIN P15   IOSTANDARD LVCMOS33 } [get_ports { control[1] }];
set_property -dict { PACKAGE_PIN W13   IOSTANDARD LVCMOS33 } [get_ports { control[2] }];
#set_property -dict { PACKAGE_PIN T16   IOSTANDARD LVCMOS33 } [get_ports { sw[3] }];


##Buttons
set_property -dict { PACKAGE_PIN K18   IOSTANDARD LVCMOS33 } [get_ports { CKE }];
set_property -dict { PACKAGE_PIN P16   IOSTANDARD LVCMOS33 } [get_ports { Reset }];
#set_property -dict { PACKAGE_PIN K19   IOSTANDARD LVCMOS33 } [get_ports { btn[2] }];
set_property -dict { PACKAGE_PIN Y16   IOSTANDARD LVCMOS33 } [get_ports { Preset }];


##LEDs
set_property -dict { PACKAGE_PIN M14   IOSTANDARD LVCMOS33 } [get_ports { suma[0] }];
set_property -dict { PACKAGE_PIN M15   IOSTANDARD LVCMOS33 } [get_ports { suma[1] }];
set_property -dict { PACKAGE_PIN G14   IOSTANDARD LVCMOS33 } [get_ports { salida[0] }];
set_property -dict { PACKAGE_PIN D18   IOSTANDARD LVCMOS33 } [get_ports { salida[1] }];

.
.
.
```

# 3. Generar Archivo Bitstream
![image](https://github.com/user-attachments/assets/4885b03e-be32-4c20-ab16-31e025eec804)
![image](https://github.com/user-attachments/assets/053fe984-6a60-47aa-b445-79d93f68f741)
![image](https://github.com/user-attachments/assets/a0326c58-30ec-4caa-aadf-238cc6932630)


# 4. Añadir Archivo Bitstream a la Zybo
![image](https://github.com/user-attachments/assets/6c155e07-4928-4544-9b50-b215afd210be)

