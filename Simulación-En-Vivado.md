## 1. Cambiar datos
## 2. Test bench
### 2.1. Normal
### 2.2. Ficheros
Los códgios de test bench se encuentran en [este directorio](https://github.com/IvanCS-Chenfu/VHDL/tree/main/Simulaci%C3%B3n%20Vivado/Ficheros%20de%20Est%C3%ADmulos) y son archivos .vhd. El código que vamos a comentar es [el siguiente](https://github.com/IvanCS-Chenfu/VHDL/blob/main/Simulaci%C3%B3n%20Vivado/Ficheros%20de%20Est%C3%ADmulos/ROM_Estimulos.txt) 

En un principio añadimos en la arquitectura del Test_Bench las entidades de las cuales queremos realizar el test bench. Lo unico que cambiaremos es que en vez de poner ```entity``` podnremos ```component```

```vhd
component ROM is
    generic (N_Bits_Dir : Natural := 3);
    Port (   Direccion : in STD_LOGIC_VECTOR (N_Bits_Dir - 1 downto 0);
             Dato : out STD_LOGIC_VECTOR (N_Bits_Dato - 1 downto 0)
          );
end component ROM;

component MUX is
    generic( N_Bits_Dir : Natural :=3);
    Port   ( Direccion  : in STD_LOGIC_VECTOR   (N_Bits_Dir - 1 downto 0);
             Dato       : out STD_LOGIC_VECTOR  (N_Bits_Dato - 1 downto 0);
             Tabla_ROM  : in Tabla(0 to 2**N_Bits_Dir-1));
end component MUX;
```

A continuación añadiremos todas las señales, variables y constantes necesarias para realizar nuestro test bench. Mínimo se deberá copiar y pegar todas las entradas y salidas de nuestras entidades, ya que hay que diferencial entre las señales de la entidad y las señales utilzadas en el test bench.


```vhd
constant n : integer := 3;
constant SEMI_PERIODO : Time := 10ns;
constant PERIODO : Time := 2*SEMI_PERIODO;

signal Direccion: std_logic_vector(n-1 downto 0);
signal Dato_ROM: std_logic_vector(N_Bits_Dato-1 downto 0);
signal Dato_MUX: std_logic_vector(N_Bits_Dato-1 downto 0);
signal Tabla_ROM: Tabla(0 to 2**n-1):=
    (
        ('1','0','1','0','1','0','1','0'),
        b"1011_1011",
        x"CC",
        x"DD",
        x"EE",
        x"FF",
        (others => '0'),
        (0|4 => '1', others => '0')
    );

```

Dentro del begin de la arquitectura añadiremos tantas DUTs como entidades tengamos. Aquí asignaremos que señales del test bench corresponden con las señales de entrada y salida de cada entidad

```vhd
DUT1 : ROM generic map(n) port map(Direccion => Direccion, Dato => Dato_ROM);
DUT2 : MUX generic map(n) port map(Direccion => Direccion, Dato => Dato_MUX, Tabla_ROM => Tabla_ROM);
```
Las entradas se pueden controlar tanto por el fichero de estímulos como en el propio test bench, por ejemplo, si se tienen señales del "clk", "clock_Enable", "reset", "trigger", etc, se pueden añadir estas funciones también:

```vhd
CLOCK : process
    begin
        clk <= '0';
        wait for SEMI_PERIODO;
        clk <= '1';
        wait for SEMI_PERIODO;
end process CLOCK;

CLOCK_E : process
    begin
        cke <= '0';
        wait;
end process CLOCK_E;

RESETEAR : process
    begin
        reset <= '0';
        wait for 4*20*PERIODO;
        reset <= '1';
        wait for PERIODO;
        reset <= '0';
        wait;
end process RESETEAR;

TRIGG : process
    begin
        for i in 0 to 22 loop
            Trigger <= '1';
            wait for PERIODO_3;
            Trigger <= '0';
            wait for PERIODO;
        end loop;
        
        Trigger <= '1';
        wait for PERIODO;
        Trigger <= '0';
        wait for PERIODO;
end process TRIGG;
```
Finalmente lo único que nos queda es nuestro proceso de esímulos de fichero.

Nuestro [fichero de estímulos](https://github.com/IvanCS-Chenfu/VHDL/blob/main/Simulaci%C3%B3n%20Vivado/Ficheros%20de%20Est%C3%ADmulos/ROM_Estimulos.txt) tendra el siguiente formato.
```
# Delay Time (ns)	Input (Direccion(3)).

    10.5 ns		000
    10.5 ns		001
    10.5 ns		010
    10.5 ns		011
    10.5 ns		100
    10.5 ns		101
    10.5 ns		110
    10.5 ns		111
```
Esto significa que, yendo de fila en fila, al pasar el tiempo de la columna izquierda, las entradas serán la de la derecha.

En nuestro proceso de estímulos de fichero habrá que cambiar cosas dependiendo de nuestra entrada.
Habrá que cambiar el tamaño:
```vhd
variable     Input_Data : BIT_VECTOR( n-1 downto 0 ) := ( OTHERS => '0' );
```

Habrá que cambiar la ruta donde se encuentra nuestro fichero de estímulos y donde se generará un excel con nuestros estímulos:
```vhd
file_open(  Input_File, "C:\Users\sisauto\Desktop\Ejercicio3SEA\ROM_Estimulos.txt", read_mode );
file_open( Output_File, "C:\Users\sisauto\Desktop\Ejercicio3SEA\ROM_Estimulos.csv", write_mode );
```

Y finalmente, habrña que decir cuantos bits de nuestro fichero de estímulos corresponden a cada entrada (en este caso solo hay una entrada).
```vhd
Direccion <= TO_STDLOGICVECTOR( Input_Data )(n-1 downto 0);
```