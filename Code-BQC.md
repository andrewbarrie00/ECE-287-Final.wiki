library IEEE;
use IEEE.STD_LOGIC_1164.all;
use IEEE.STD_LOGIC_ARITH.all;
use IEEE.STD_LOGIC_UNSIGNED.all;
use IEEE.NUMERIC_STD.ALL;

entity quantum is
port (clk, reset,a,b,c,w,rst,ac28 : in  std_logic;
w1,x1,y1,z1,red,alpha          : out std_logic;
    HSYNC : out  STD_LOGIC;
           VSYNC, vgaclk : out  STD_LOGIC;
           RGB : out  STD_LOGIC_VECTOR (2 downto 0)); 
end quantum;

architecture beh of quantum is

type state_type is (STATE_A, STATE_B, STATE_C,STATE_D, STATE_A1, STATE_A2, STATE_B1, STATE_B2,STATE_C1,STATE_C2,
STATE_D1,STATE_D2,STATE_E1,STATE_E2,STATE_F1,STATE_F2,STATE_F3,STATE_4A1, STATE_4A2, STATE_4B1, STATE_4B2,STATE_4C1,STATE_4C2,STATE_4D1,STATE_4D2,STATE_4E1,STATE_4E2,STATE_4F1,STATE_4F2);
signal state : state_type := STATE_A;
type state_type1 is (STATE_had,STATE_xnot,STATE_knot,STATE_rst);
signal state1 : state_type1 := STATE_had;
signal counter : std_logic_vector(24 downto 0); 

signal w2 : std_logic;  
signal x : std_logic;  
signal y : std_logic;  
signal z : std_logic;
signal had : std_logic;  
signal xnot : std_logic;  
signal knot : std_logic;    
signal CLK_1HZ : std_logic;  
signal abc : std_logic;  

	signal clk25 : std_logic := '0';
	constant HD : integer := 639;  --  639   Horizontal Display (640)
	constant HFP : integer := 16;         --   16   Right border (front porch)
	constant HSP : integer := 96;       --   96   Sync pulse (Retrace)
	constant HBP : integer := 48;        --   48   Left boarder (back porch)
	constant VD : integer := 479;   --  479   Vertical Display (480)
	constant VFP : integer := 10;       	 --   10   Right border (front porch)
	constant VSP : integer := 2;				 --    2   Sync pulse (Retrace)
	constant VBP : integer := 33;       --   33   Left boarder (back porch)
	signal hPos : integer := 0;
	signal vPos : integer := 0;
	signal go : std_logic;
	signal go2 : std_logic;
	signal a0 : std_logic;  
	signal b0 : std_logic;  
	signal c0 : std_logic;
	signal CLKb : std_logic ;
	signal counterb : std_logic_vector(19 downto 0);
	signal videoOn : std_logic := '0';
	signal counter2 : integer := 0;


begin

red <=CLK_1Hz;
w1<= w2;
x1<= x;
y1<= y;
z1<= z;

--last:process(CLK)
--begin
	--	if (CLK_1Hz'event and CLK_1Hz= '1') then
		--	if a='0' and b ='1' and c ='1' then
		--	go <= '1';
	--		elsif a='1' and b ='0' and c ='1'  then
		--	go <='1';
--			elsif a='1' and b ='1' and c ='0' then
	--		go<='1';
		--	end if;
--		elsif go2='1' then
	--	go<='0';
	--end if;
	
--	if (CLK_1Hz= '0') then
--	go2<='1';
--	else
--	go2<='0';
--	end if;
	
--end process;
alpha <=go;


clk_div:process(CLK)
begin
	if(CLK'event and CLK = '1')then
		clk25 <= not clk25;
	end if;
end process;

Prescaler: process (CLK)
begin
if a='0' then a0<='0'; else a0<='1'; end if;
if b='0' then b0<='0'; else b0<='1'; end if;
if c='0' then c0<='0'; else c0<='1'; end if;

if CLK'event and CLK= '1' then
if counter < "1011111010111100001000000" then
counter <= counter + 1;
else
CLK_1Hz <= not CLK_1Hz;
counter <= (others => '0');
end if;
end if;
end process Prescaler;

--elsif CLK_1Hz'event and CLK_1Hz= '1' then

prob: process (clk, reset,w,a,b,c,CLK_1Hz)
begin  
if reset = '1' then 
z <= '0';
state <= STATE_A;
elsif CLK_1Hz'event and CLK_1Hz= '1'  then
case state is
when STATE_A =>
w2 <= '1';
x <= '0';
y <= '0';
z <= '0';
if w = '0' then
	if a='0' and b ='1' and c ='1' then
	state <= STATE_E1;
	go<= not go;
	elsif a='1' and b ='0' and c ='1' then
	state <= STATE_A;
	go<= not go;
	elsif a='1' and b ='1' and c ='0' then
	state <= STATE_C;
	go<= not go;
	else
	state <= STATE_A;
	end if;
	elsif w = '1' then
	if a='0' and b ='1' and c ='1' then
	state <= STATE_A1;
		go<= not go;
	elsif a='1' and b ='0' and c ='1' then
	state <= STATE_A;
	go<= not go;
	elsif a='1' and b ='1' and c ='0' then
	state <= STATE_B;
	go<= not go;
	else
	state <= STATE_A;
	end if;
	else
	state <= STATE_A;
end if;

when STATE_B=>
w2 <= '1';
x <= '0';
y <= '0';
z <= '0';
if w = '0' then
	if a='0' and b ='1' and c ='1' then
	state <= STATE_F1;
	go<= not go;
	elsif a='1' and b ='0' and c ='1' then
	state <= STATE_D;
	go<= not go;
	elsif a='1' and b ='1' and c ='0' then
	state <= STATE_D;
	go<= not go;
	else
	state <= STATE_B;
	end if;
	elsif w = '1' then
	if a='0' and b ='1' and c ='1' then
	state <= STATE_A2;
	go<= not go;
	elsif a='1' and b ='0' and c ='1' then
	state <= STATE_B;
	go<= not go;
	elsif a='1' and b ='1' and c ='0' then
	state <= STATE_A;
	go<= not go;
	else
	state <= STATE_B;
	end if;
	else
	state <= STATE_B;
end if;

when STATE_C =>
w2 <= '0';
x <= '0';
y <= '1';
z <= '0';
if w = '0' then
	if a='0' and b ='1' and c ='1' then
	state <= STATE_E2;
	go<= not go;
	elsif a='1' and b ='0' and c ='1' then
	state <= STATE_C;
	go<= not go;
	elsif a='1' and b ='1' and c ='0' then
	state <= STATE_A;
	go<= not go;
	else
	state <= STATE_C;
	end if;
	elsif w = '1' then
	if a='0' and b ='1' and c ='1' then
	state <= STATE_C1;
	go<= not go;
	elsif a='1' and b ='0' and c ='1' then
	state <= STATE_D;
	go<= not go;
	elsif a='1' and b ='1' and c ='0' then
	state <= STATE_D;
	go<= not go;
	else
	state <= STATE_C;
	end if;
	else
	state <= STATE_C;
end if;

when STATE_D =>
w2 <= '0';
x <= '0';
y <= '0';
z <= '1';
if w = '0' then
	if a='0' and b ='1' and c ='1' then
	state <= STATE_F2;
	go<= not go;
	elsif a='1' and b ='0' and c ='1' then
	state <= STATE_B;
	go<= not go;
	elsif a='1' and b ='1' and c ='0' then
	state <= STATE_B;
	go<= not go;
	else
	state <= STATE_D;
	end if;
	elsif w = '1' then
	if a='0' and b ='1' and c ='1' then
	state <= STATE_C2;
	go<= not go;
	elsif a='1' and b ='0' and c ='1' then
	state <= STATE_C;
	go<= not go;
	elsif a='1' and b ='1' and c ='0' then
	state <= STATE_C;
	go<= not go;
	else
	state <= STATE_D;
	end if;
	else
	state <= STATE_D;
end if;

when STATE_A1 =>
w2 <= '1';
x <= '1';
y <= '0';
z <= '0';
if w = '0' then
	if a='0' and b ='1' and c ='1'  then
	state <= STATE_4A1;
	go<= not go;
	elsif a='1' and b ='0' and c ='1' then
	state <= STATE_D1;
	go<= not go;
	elsif a='1' and b ='1' and c ='0' then
	state <= STATE_D1;
	go<= not go;
	else
	state <= STATE_A1;
	end if;
	elsif w = '1' then
	if a='0' and b ='1' and c ='1' then
	state <= STATE_A;
	go<= not go;
	elsif a='1' and b ='0' and c ='1' then
	state <= STATE_A1;
	go<= not go;
	elsif a='1' and b ='1' and c ='0' then
	state <= STATE_A1;
	go<= not go;
	else
	state <= STATE_A1;
	end if;
	else
	state <= STATE_A1;
end if;

when STATE_A2 =>
w2 <= '1';
x <= '1';
y <= '0';
z <= '0';
if w = '0' then
	if a='0' and b ='1' and c ='1' then
	state <= STATE_4A2;
	go<= not go;
	elsif a='1' and b ='0' and c ='1' then
	state <= STATE_C2;
	go<= not go;
	elsif a='1' and b ='1' and c ='0' then
	state <= STATE_D2;
	go<= not go;
	else
	state <= STATE_A2;
	end if;
	elsif w = '1' then
	if a='0' and b ='1' and c ='1' then
	state <= STATE_B;
	go<= not go;
	elsif a='1' and b ='0' and c ='1' then
	state <= STATE_A2;
	go<= not go;
	elsif a='1' and b ='1' and c ='0' then
	state <= STATE_A2;
	go<= not go;
	else
	state <= STATE_A2;
	end if;
	else
	state <= STATE_A2;
end if;

when STATE_B1 =>
w2 <= '0';
x <= '1';
y <= '1';
z <= '0';
if w = '0' then
	if a='0' and b ='1' and c ='1' then
	state <= STATE_4B1;
	go<= not go;
	elsif a='1' and b ='0' and c ='1' then
	state <= STATE_C2;
	go<= not go;
	elsif a='1' and b ='1' and c ='0' then
	state <= STATE_D2;
	go<= not go;
	else
	state <= STATE_B1;
	end if;
	elsif w = '1' then
	if a='0' and b ='1' and c ='1' then
	state <= STATE_4B2;
	go<= not go;
	elsif a='1' and b ='0' and c ='1' then
	state <= STATE_F1;
	go<= not go;
	elsif a='1' and b ='1' and c ='0' then
	state <= STATE_D1;
	go<= not go;
	else
	state <= STATE_B1;
	end if;
	else
	state <= STATE_B1;
end if;

when STATE_B2 =>
w2 <= '0';
x <= '1';
y <= '1';
z <= '0';
if w = '0' then
	if a='0' and b ='1' and c ='1' then
	state <= STATE_4B2;
	go<= not go;
	elsif a='1' and b ='0' and c ='1' then
	state <= STATE_C1;
	go<= not go;
	elsif a='1' and b ='1' and c ='0' then
	state <= STATE_D1;
	go<= not go;
	else
	state <= STATE_B2;
	end if;
	elsif w = '1' then
	if a='0' and b ='1' and c ='1' then
	state <= STATE_A;
	go<= not go;
	elsif a='1' and b ='0' and c ='1' then
	state <= STATE_F2;
	go<= not go;
	elsif a='1' and b ='1' and c ='0' then
	state <= STATE_D1;
	go<= not go;
	else
	state <= STATE_B2;
	end if;
	else
	state <= STATE_B2;
end if;

when STATE_C1 =>
w2 <= '0';
x <= '0';
y <= '1';
z <= '1';
if w = '0' then
	if a='0' and b ='1' and c ='1' then
	state <= STATE_4C1;
	go<= not go;
	elsif a='1' and b ='0' and c ='1' then
	state <= STATE_C;
	go<= not go;
	elsif a='1' and b ='1' and c ='0' then
	state <= STATE_A1;
	go<= not go;
	else
	state <= STATE_C1;
	end if;
	elsif w = '1' then
	if a='0' and b ='1' and c ='1' then
	state <= STATE_D;
	go<= not go;
	elsif a='1' and b ='0' and c ='1' then
	state <= STATE_C1;
	go<= not go;
	elsif a='1' and b ='1' and c ='0' then
	state <= STATE_C1;
	go<= not go;
	else
	state <= STATE_C1;
	end if;
	else
	state <= STATE_C1;
end if;


when STATE_C2 =>
w2 <= '0';
x <= '0';
y <= '1';
z <= '1';
if w = '0' then
	if a='0' and b ='1' and c ='1' then
	state <= STATE_4C2;
	go<= not go;
	elsif a='1' and b ='0' and c ='1' then
	state <= STATE_C;
	go<= not go;
	elsif a='1' and b ='1' and c ='0' then
	state <= STATE_A2;
	go<= not go;
	else
	state <= STATE_C1;
	end if;
	elsif w = '1' then
	if a='0' and b ='1' and c ='1' then
	state <= STATE_C;
	go<= not go;
	elsif a='1' and b ='0' and c ='1' then
	state <= STATE_C2;
	go<= not go;
	elsif a='1' and b ='1' and c ='0' then
	state <= STATE_C2;
	go<= not go;
	else
	state <= STATE_C2;
	end if;
	else
	state <= STATE_C2;
end if;

when STATE_D1 =>
w2 <= '1';
x <= '0';
y <= '0';
z <= '1';
if w = '0' then
	if a='0' and b ='1' and c ='1' then
	state <= STATE_4D1;
	go<= not go;
	elsif a='1' and b ='0' and c ='1' then
	state <= STATE_A1;
		go<= not go;
	elsif a='1' and b ='1' and c ='0' then
	state <= STATE_A1;
	go<= not go;
	else
	state <= STATE_D1;
	end if;
	elsif w = '1' then
	if a='0' and b ='1' and c ='1' then
	state <= STATE_4D1;
	go<= not go;
	elsif a='1' and b ='0' and c ='1' then
	state <= STATE_E2;
	go<= not go;
	elsif a='1' and b ='1' and c ='0' then
	state <= STATE_E1;
	go<= not go;
	else
	state <= STATE_D1;
	end if;
	else
	state <= STATE_D1;
end if;

when STATE_D2 =>
w2 <= '1';
x <= '0';
y <= '0';
z <= '1';
if w = '0' then
	if a='0' and b ='1' and c ='1' then
	state <= STATE_4D2;
	go<= not go;
	elsif a='1' and b ='0' and c ='1' then
	state <= STATE_B2;
	go<= not go;
	elsif a='1' and b ='1' and c ='0' then
	state <= STATE_E2;
	go<= not go;
	else
	state <= STATE_C1;
	end if;
	elsif w = '1' then
	if a='0' and b ='1' and c ='1' then
	state <= STATE_4D1;
	go<= not go;
	elsif a='1' and b ='0' and c ='1' then
	state <= STATE_E2;
	go<= not go;
	elsif a='1' and b ='1' and c ='0' then
	state <= STATE_A2;
	go<= not go;
	else
	state <= STATE_D2;
	end if;
	else
	state <= STATE_D2;
end if;

when STATE_E1 =>
w2 <= '1';
x <= '0';
y <= '1';
z <= '0';
if w = '0' then
	if a='0' and b ='1' and c ='1' then
	state <= STATE_A;
	go<= not go;
	elsif a='1' and b ='0' and c ='1' then
	state <= STATE_E1;
	go<= not go;
	elsif a='1' and b ='1' and c ='0' then
	state <= STATE_E1;
	go<= not go;
	else
	state <= STATE_E1;
	end if;
	elsif w = '1' then
	if a='0' and b ='1' and c ='1' then
	state <= STATE_4E1;
	go<= not go;
	elsif a='1' and b ='0' and c ='1' then
	state <= STATE_F1;
	go<= not go;
	elsif a='1' and b ='1' and c ='0' then
	state <= STATE_F1;
	go<= not go;
	else
	state <= STATE_E1;
	end if;
	else
	state <= STATE_E1;
end if;

when STATE_E2 =>
w2 <= '1';
x <= '0';
y <= '1';
z <= '0';
if w = '0' then
	if a='0' and b ='1' and c ='1' then
	state <= STATE_C;
	go<= not go;
	elsif a='1' and b ='0' and c ='1' then
	state <= STATE_E2;
	go<= not go;
	elsif a='1' and b ='1' and c ='0' then
	state <= STATE_E2;
	go<= not go;
	else
	state <= STATE_E2;
	end if;
	elsif w = '1' then
	if a='0' and b ='1' and c ='1' then
	state <= STATE_4E2;
	go<= not go;
	elsif a='1' and b ='0' and c ='1' then
	state <= STATE_D2;
	go<= not go;
	elsif a='1' and b ='1' and c ='0' then
	state <= STATE_F2;
	go<= not go;
	else
	state <= STATE_E2;
	end if;
	else
	state <= STATE_E2;
end if;

when STATE_F1 =>
w2 <= '0';
x <= '1';
y <= '0';
z <= '1';
if w = '0' then
	if a='0' and b ='1' and c ='1' then
	state <= STATE_D;
	go<= not go;
	elsif a='1' and b ='0' and c ='1' then
	state <= STATE_F1;
	go<= not go;
	elsif a='1' and b ='1' and c ='0' then
	state <= STATE_F1;
	go<= not go;
	else
	state <= STATE_F1;
	end if;
	elsif w = '1' then
	if a='0' and b ='1' and c ='1' then
	state <= STATE_4F1;
	go<= not go;
	elsif a='1' and b ='0' and c ='1' then
	state <= STATE_B;
	go<= not go;
	elsif a='1' and b ='1' and c ='0' then
	state <= STATE_E1;
	go<= not go;
	else
	state <= STATE_F2;
	end if;
	else
	state <= STATE_F2;
end if;

when STATE_F2 =>
w2 <= '0';
x <= '1';
y <= '0';
z <= '1';
if w = '0' then
	if a='0' and b ='1' and c ='1' then
	state <= STATE_4F2;
	go<= not go;
	elsif a='1' and b ='0' and c ='1' then
	state <= STATE_F2;
	go<= not go;
	elsif a='1' and b ='1' and c ='0' then
	state <= STATE_F2;
	go<= not go;
	else
	state <= STATE_F2;
	end if;
	elsif w = '1' then
	if a='0' and b ='1' and c ='1' then
	state <= STATE_D;
	go<= not go;
	elsif a='1' and b ='0' and c ='1' then
	state <= STATE_C2;
	go<= not go;
	elsif a='1' and b ='1' and c ='0' then
	state <= STATE_F2;
	go<= not go;
	else
	state <= STATE_F2;
	end if;
	else
	state <= STATE_F2;
end if;

when STATE_F3 =>
w2 <= '0';
x <= '1';
y <= '0';
z <= '1';
if w = '0' then
	if a='0' and b ='1' and c ='1' then
	state <= STATE_4F2;
	go<= not go;
	elsif a='1' and b ='0' and c ='1' then
	state <= STATE_A2;
	go<= not go;
	elsif a='1' and b ='1' and c ='0' then
	state <= STATE_E1;
	go<= not go;
	else
	state <= STATE_F3;
	end if;
	elsif w = '1' then
	if a='0' and b ='1' and c ='1' then
	state <= STATE_4D1;
	go<= not go;
	elsif a='1' and b ='0' and c ='1' then
	state <= STATE_B2;
	go<= not go;
	elsif a='1' and b ='1' and c ='0' then
	state <= STATE_F3;
	go<= not go;
	else
	state <= STATE_F3;
	end if;
	else
	state <= STATE_F3;
end if;


when STATE_4A1 =>
w2<= '1';
x <= '1';
y <= '1';
z <= '1';
if w = '0' then
	if a='0' and b ='1' and c ='1' then
	state <= STATE_A1;
	go<= not go;
	else
	state <= STATE_4A1;
	end if;
	elsif w = '1' then
	if a='0' and b ='1' and c ='1' then
	state <= STATE_E1;
	go<= not go;
	else
	state <= STATE_4A1;
	end if;
	else
	state <= STATE_4A1;
end if;

when STATE_4A2 =>
w2 <= '1';
x <= '1';
y <= '1';
z <= '1';
if w = '0' then
	if a='0' and b ='1' and c ='1' then
	state <= STATE_F1;
	go<= not go;
	else
	state <= STATE_4A2;
	end if;
	elsif w = '1' then
	if a='0' and b ='1' and c ='1' then
	state <= STATE_A2;
	go<= not go;
	else
	state <= STATE_4A2;
	end if;
	else
	state <= STATE_4A2;
end if;

when STATE_4B1 =>
w2 <= '1';
x <= '1';
y <= '1';
z <= '1';
if w = '0' then
	if a='0' and b ='1' and c ='1' then
	state <= STATE_B2;
	go<= not go;
	else
	state <= STATE_4A2;
	end if;
	elsif w = '1' then
	if a='0' and b ='1' and c ='1' then
	state <= STATE_B1;
	go<= not go;
	else
	state <= STATE_4B1;
	end if;
	else
	state <= STATE_4B1;
end if;

when STATE_4B2 =>
w2 <= '1';
x <= '1';
y <= '1';
z <= '1';
if w = '0' then
	if a='0' and b ='1' and c ='1' then
	state <= STATE_4B1;
	go<= not go;
	else
	state <= STATE_B1;
	end if;
	elsif w = '1' then
	if a='0' and b ='1' and c ='1' then
	state <= STATE_B2;
	go<= not go;
	else
	state <= STATE_4B2;
	end if;
	else
	state <= STATE_4B2;
end if;

when STATE_4C1 =>
w2 <= '1';
x <= '1';
y <= '1';
z <= '1';
if w = '0' then
	if a='0' and b ='1' and c ='1' then
	state <= STATE_C1;
	go<= not go;
	else
	state <= STATE_4C1;
	end if;
	elsif w = '1' then
	if a='0' and b ='1' and c ='1' then
	state <= STATE_F2;
	go<= not go;
	else
	state <= STATE_4C1;
	end if;
	else
	state <= STATE_4C1;
end if;

when STATE_4C2 =>
w2 <= '1';
x <= '1';
y <= '1';
z <= '1';
if w = '0' then
	if a='0' and b ='1' and c ='1' then
	state <= STATE_E2;
	go<= not go;
	else
	state <= STATE_4C2;
	end if;
	elsif w = '1' then
	if a='0' and b ='1' and c ='1' then
	state <= STATE_C2;
	go<= not go;
	else
	state <= STATE_4C2;
	end if;
	else
	state <= STATE_4C2;
end if;

when STATE_4D1 =>
w2 <= '1';
x <= '1';
y <= '1';
z <= '1';
if w = '0' then
	if a='0' and b ='1' and c ='1' then
	state <= STATE_D1;
	go<= not go;
	else
	state <= STATE_4D1;
	end if;
	elsif w = '1' then
	if a='0' and b ='1' and c ='1' then
	state <= STATE_E1;
	go<= not go;
	else
	state <= STATE_4D1;
	end if;
	else
	state <= STATE_4D1;
end if;

when STATE_4D2 =>
w2 <= '1';
x <= '1';
y <= '1';
z <= '1';
if w = '0' then
	if a='0' and b ='1' and c ='1' then
	state <= STATE_D2;
	go<= not go;
	else
	state <= STATE_4D2;
	end if;
	elsif w = '1' then
	if a='0' and b ='1' and c ='1' then
	state <= STATE_D2;
	go<= not go;
	else
	state <= STATE_4D2;
	end if;
	else
	state <= STATE_4D2;
end if;

when STATE_4E1 =>
w2 <= '1';
x <= '1';
y <= '1';
z <= '1';
if w = '0' then
	if a='0' and b ='1' and c ='1' then
	state <= STATE_E1;
	go<= not go;
	else
	state <= STATE_4E1;
	end if;
	elsif w = '1' then
	if a='0' and b ='1' and c ='1' then
	state <= STATE_A1;
	go<= not go;
	else
	state <= STATE_4E1;
	end if;
	else
	state <= STATE_4E1;
end if;

when STATE_4E2 =>
w2 <= '1';
x <= '1';
y <= '1';
z <= '1';
if w = '0' then
	if a='0' and b ='1' and c ='1' then
	state <= STATE_C1;
	go<= not go;
	else
	state <= STATE_4E2;
	end if;
	elsif w = '1' then
	if a='0' and b ='1' and c ='1' then
	state <= STATE_E2;
	go<= not go;
	else
	state <= STATE_4E2;
	end if;
	else
	state <= STATE_4E2;
end if;

when STATE_4F1 =>
w2 <= '1';
x <= '1';
y <= '1';
z <= '1';
if w = '0' then
	if a='0' and b ='1' and c ='1' then
	state <= STATE_E2;
	go<= not go;
	else
	state <= STATE_4F1;
	end if;
	elsif w = '1' then
	if a='0' and b ='1' and c ='1' then
	state <= STATE_F1;
	go<= not go;
	elsif a='1' and b ='0' and c ='1' then
	state <= STATE_F2;
	go<= not go;
	else
	state <= STATE_4F1;
	end if;
	else
	state <= STATE_4F1;
end if;


when others => null;
end case;
end if;
end process prob;

process(CLK)
begin
if CLK'event and CLK = '1' then 
if counterb < "0001001100010010110100000" then
counterb <= counterb + 1;
else
Clkb <= not clkb;
counterb <= (others => '0');
		end if;
end if;
end process;

vgaclk <= clk25;


Horizontal_position_counter:process(clk25, RST)
begin
	if(RST = '1')then
		hpos <= 0;
	elsif(clk25'event and clk25 = '1')then
		if (hPos = (HD + HFP + HSP + HBP)) then
			hPos <= 0;
		else
			hPos <= hPos + 1;
		end if;
	end if;
end process;

Vertical_position_counter:process(clk25, RST, hPos)
begin
	if(RST = '1')then
		vPos <= 0;
	elsif(clk25'event and clk25 = '1')then
		if(hPos = (HD + HFP + HSP + HBP))then
			if (vPos = (VD + VFP + VSP + VBP)) then
				vPos <= 0;
			else
				vPos <= vPos + 1;
			end if;
		end if;
	end if;
end process;

Horizontal_Synchronisation:process(clk25, RST, hPos)
begin
	if(RST = '1')then
		HSYNC <= '0';
	elsif(clk25'event and clk25 = '1')then
		if((hPos <= (HD + HFP)) OR (hPos > HD + HFP + HSP))then
			HSYNC <= '1';
		else
			HSYNC <= '0';
		end if;
	end if;
end process;


Vertical_Synchronisation:process(clk25, RST, vPos)
begin
	if(RST = '1')then
		VSYNC <= '0';
	elsif(clk25'event and clk25 = '1')then
		if((vPos <= (VD + VFP)) OR (vPos > VD + VFP + VSP))then
			VSYNC <= '1';
		else
			VSYNC <= '0';
		end if;
	end if;
end process;

video_on:process(clk25, RST, hPos, vPos)
begin
	if(RST = '1')then
		videoOn <= '0';
	elsif(clk25'event and clk25 = '1')then
		if(hPos <= HD and vPos <= VD)then
			videoOn <= '1';
		else
			videoOn <= '0';
		end if;
	end if;
end process;

draw:process(clk25, RST, hPos, vPos, videoOn)
begin
	if(RST = '1')then
		RGB <= "000";
	elsif(clk25'event and clk25 = '1')then
		if(videoOn = '1')then
				if (ac28 = '1' and((hPos >= 110 and hPos <= 160) AND (vPos >=275  and vPos <= 475))) and (w2='1' and x='0' and y='0' and z='0') then--w2
				RGB <= "001";
				elsif (ac28 = '1' and((hPos >= 110 and hPos <= 160) AND (vPos >=375  and vPos <= 475))) and (w2='1' and (x='1' xor y='1' xor z='1')) and not (w2='1' and x='1' and y='1' and z='1') then
				RGB <= "001";
				elsif (ac28 = '1' and((hPos >= 110 and hPos <= 160) AND (vPos >=425  and vPos <= 475))) and (w2='1' and x='1' and y='1' and z='1') then
				RGB <= "001";
				elsif (ac28 = '1' and((hPos >=180  and hPos <= 230) AND (vPos >=275 and vPos <= 475))) and (w2='0' and x='1' and y='0' and z='0') then--x
				RGB <= "010";
				elsif (ac28 = '1' and((hPos >=180  and hPos <= 230) AND (vPos >=375 and vPos <= 475))) and (x='1' and (w2='1' xor y='1' xor z='1')) and not (w2='1' and x='1' and y='1' and z='1') then
				RGB <= "010";
				elsif (ac28 = '1' and((hPos >=180  and hPos <= 230) AND (vPos >=425  and vPos <= 475))) and (w2='1' and x='1' and y='1' and z='1') then--x
				RGB <= "010";
				elsif (ac28 = '1' and((hPos >=250  and hPos <= 300) AND (vPos >=275 and vPos <= 475))) and (w2='0' and x='0' and y='1' and z='0') then--y
				RGB <= "100";
				elsif (ac28 = '1' and((hPos >=250  and hPos <= 300) AND (vPos >=375 and vPos <= 475))) and (y='1' and (x='1' xor w2='1' xor z='1')) and not (w2='1' and x='1' and y='1' and z='1') then
				RGB <= "100";
				elsif (ac28 = '1' and((hPos >=250  and hPos <= 300) AND (vPos >=425  and vPos <= 475))) and (w2='1' and x='1' and y='1' and z='1') then--y
				RGB <= "100";
				elsif (ac28 = '1' and((hPos >=320  and hPos <= 370) AND (vPos >=275 and vPos <= 475))) and (w2='0' and x='0' and y='0' and z='1') then--z
				RGB <= "101";
				elsif (ac28 = '1' and((hPos >=320  and hPos <= 370) AND (vPos >=375 and vPos <= 475))) and (z='1' and (x='1' xor y='1' xor w2='1')) and not (w2='1' and x='1' and y='1' and z='1')then
				RGB <= "101";
				elsif (ac28 = '1' and((hPos >=320  and hPos <= 370) AND (vPos >=425  and vPos <= 475))) and (w2='1' and x='1' and y='1' and z='1') then--z
				RGB <= "101";
				elsif (ac28 = '1' and((hPos >=60  and hPos <= 90) AND (vPos >=275 and vPos <= 285)))  then
				RGB <= "011";
				elsif (ac28 = '1' and((hPos >=60  and hPos <= 90) AND (vPos >=325 and vPos <= 335)))  then
				RGB <= "011";
				elsif (ac28 = '1' and((hPos >=60  and hPos <= 90) AND (vPos >=375 and vPos <= 385)))  then
				RGB <= "011";
				elsif (ac28 = '1' and((hPos >=60  and hPos <= 90) AND (vPos >=425 and vPos <= 435)))  then
				RGB <= "011";
				
				elsif (ac28 = '1' and((hPos >=65  and hPos <= 70) AND (vPos >=100 and vPos <= 150))) and had='1'  then
				RGB <= "101";
				elsif (ac28 = '1' and((hPos >=70  and hPos <= 75) AND (vPos >=120 and vPos <= 130))) and had='1'  then
				RGB <= "101";
				elsif (ac28 = '1' and((hPos >=75  and hPos <= 80) AND (vPos >=100 and vPos <= 150))) and had='1'  then
				RGB <= "101";
				elsif (ac28 = '1' and((hPos >=110  and hPos <= 115) AND (vPos >=100 and vPos <= 150))) and knot='1'  then
				RGB <= "011";
				elsif (ac28 = '1' and((hPos >=115  and hPos <= 120) AND (vPos >=105 and vPos <= 125))) and knot='1'  then
				RGB <= "011";
				elsif (ac28 = '1' and((hPos >=120  and hPos <= 125) AND (vPos >=125 and vPos <= 145))) and knot='1'  then
				RGB <= "011";
				elsif (ac28 = '1' and((hPos >=125  and hPos <= 130) AND (vPos >=100 and vPos <= 150))) and knot='1'  then
				RGB <= "011";
				elsif (ac28 = '1' and((hPos >=160  and hPos <= 170) AND (vPos >=100 and vPos <= 150))) and xnot='1'  then
				RGB <= "110";
				elsif (ac28 = '1' and((hPos >=170  and hPos <= 190) AND (vPos >=100 and vPos <= 110))) and xnot='1'  then
				RGB <= "110";
					elsif (ac28 = '1' and((hPos >=170  and hPos <= 190) AND (vPos >=140 and vPos <= 150))) and xnot='1'  then
				RGB <= "110";
				elsif (ac28 = '1' and((hPos >=5  and hPos <= 13) AND (vPos >=245 and vPos <= 275)))then--100
				RGB <= "011";
				elsif (ac28 = '1' and((hPos >=20  and hPos <= 25) AND (vPos >=245 and vPos <= 275)))then--100
				RGB <= "011";
				elsif (ac28 = '1' and((hPos >=30  and hPos <= 35) AND (vPos >=245 and vPos <= 275)))then--100
				RGB <= "011";
				elsif (ac28 = '1' and((hPos >=20  and hPos <= 35) AND (vPos >=268 and vPos <= 275)))then--100
				RGB <= "011";
				elsif (ac28 = '1' and((hPos >=20  and hPos <= 35) AND (vPos >=245 and vPos <= 253)))then--100
				RGB <= "011";
				elsif (ac28 = '1' and((hPos >=40  and hPos <= 45) AND (vPos >=245 and vPos <= 275)))then--100
				RGB <= "011";
				elsif (ac28 = '1' and((hPos >=50  and hPos <= 55) AND (vPos >=245 and vPos <= 275)))then--100
				RGB <= "011";
				elsif (ac28 = '1' and((hPos >=40  and hPos <= 55) AND (vPos >=268 and vPos <= 275)))then--100
				RGB <= "011";
				elsif (ac28 = '1' and((hPos >=40  and hPos <= 55) AND (vPos >=245 and vPos <= 253)))then--100
				RGB <= "011";
				
				elsif (ac28 = '1' and((hPos >=115  and hPos <= 120) AND (vPos >=240 and vPos <= 270)))then--00
				RGB <= "011";
				elsif (ac28 = '1' and((hPos >=125  and hPos <= 130) AND (vPos >=240 and vPos <= 270)))then--00
				RGB <= "011";
				elsif (ac28 = '1' and((hPos >=115  and hPos <= 130) AND (vPos >=263 and vPos <= 270)))then--00
				RGB <= "011";
				elsif (ac28 = '1' and((hPos >=115  and hPos <= 130) AND (vPos >=240 and vPos <= 248)))then--00
				RGB <= "011";
				elsif (ac28 = '1' and((hPos >=140  and hPos <= 145) AND (vPos >=240 and vPos <= 270)))then--00
				RGB <= "011";
				elsif (ac28 = '1' and((hPos >=150  and hPos <= 155) AND (vPos >=240 and vPos <= 270)))then--00
				RGB <= "011";
				elsif (ac28 = '1' and((hPos >=140  and hPos <= 155) AND (vPos >=263 and vPos <= 270)))then--00
				RGB <= "011";
				elsif (ac28 = '1' and((hPos >=140  and hPos <= 155) AND (vPos >=240 and vPos <= 248)))then--00
				RGB <= "011";
				
				elsif (ac28 = '1' and((hPos >=185  and hPos <= 190) AND (vPos >=240 and vPos <= 270)))then--01
				RGB <= "011";
				elsif (ac28 = '1' and((hPos >=195  and hPos <= 200) AND (vPos >=240 and vPos <= 270)))then--01
				RGB <= "011";
				elsif (ac28 = '1' and((hPos >=185  and hPos <= 200) AND (vPos >=263 and vPos <= 270)))then--01
				RGB <= "011";
				elsif (ac28 = '1' and((hPos >=185  and hPos <= 200) AND (vPos >=240 and vPos <= 248)))then--01
				RGB <= "011";
				elsif (ac28 = '1' and((hPos >=210 and hPos <= 220) AND (vPos >=240 and vPos <= 270)))then--01
				RGB <= "011";
				
				elsif (ac28 = '1' and((hPos >=255 and hPos <= 265) AND (vPos >=240 and vPos <= 270)))then--10
				RGB <= "011";
				elsif (ac28 = '1' and((hPos >=275  and hPos <= 280) AND (vPos >=240 and vPos <= 270)))then--10
				RGB <= "011";
				elsif (ac28 = '1' and((hPos >=285  and hPos <= 290) AND (vPos >=240 and vPos <= 270)))then--10
				RGB <= "011";
				elsif (ac28 = '1' and((hPos >=275  and hPos <= 290) AND (vPos >=263 and vPos <= 270)))then--10
				RGB <= "011";
				elsif (ac28 = '1' and((hPos >=275  and hPos <= 290) AND (vPos >=240 and vPos <= 248)))then--10
				RGB <= "011";
				
				elsif (ac28 = '1' and((hPos >=330 and hPos <= 340) AND (vPos >=240 and vPos <= 270)))then--11
				RGB <= "011";
				elsif (ac28 = '1' and((hPos >=350 and hPos <= 360) AND (vPos >=240 and vPos <= 270)))then--11
				RGB <= "011";
				elsif (ac28 = '1' and w='1' and((hPos >=220 and hPos <= 245) AND (vPos >=100 and vPos <= 150)))then--1
				RGB <= "011";
				elsif (ac28 = '1' and w='0' and((hPos >=280 and hPos <= 305) AND (vPos >=100 and vPos <= 110)))then--0
				RGB <= "011";
				elsif (ac28 = '1' and w='0' and((hPos >=280 and hPos <= 285) AND (vPos >=100 and vPos <= 150)))then--0
				RGB <= "011";
				elsif (ac28 = '1' and w='0' and((hPos >=300 and hPos <= 305) AND (vPos >=100 and vPos <= 150)))then--0
				RGB <= "011";
				elsif (ac28 = '1' and w='0' and((hPos >=280 and hPos <= 305) AND (vPos >=140 and vPos <= 150)))then--0
				RGB <= "011";
			else
				RGB <= "000";
			end if;
		else
			RGB <= "000";
		end if;
	end if;
end process;

square: process (clk,reset)
begin  
if reset = '1' then 
had <= '0';
xnot <= '0';
knot <= '0';
state1 <= STATE_rst;
elsif CLK_1Hz'event and CLK_1Hz= '1' then
case state1 is

when STATE_rst =>
had <= '0';
xnot <= '0';
knot <= '0';
if a0 = '0' then
	state1 <= STATE_had;
elsif b0 = '0' then
state1 <= STATE_xnot;
elsif c0 = '0' then
	state1 <= STATE_knot;
end if;

when STATE_had =>
had <= '1';
xnot <= '0';
knot <= '0';
if a0 = '0' then
	state1 <= STATE_had;
elsif b0 = '0' then
state1 <= STATE_xnot;
elsif c0 = '0' then
	state1 <= STATE_knot;
end if;

when STATE_xnot =>
had <= '0';
xnot <= '1';
knot <= '0';
if a0 = '0' then
	state1 <= STATE_had;
elsif b0 = '0' then
state1 <= STATE_xnot;
elsif c0 = '0' then
	state1 <= STATE_knot;
end if;

when STATE_knot =>
had <= '0';
xnot <= '0';
knot <= '1';
if a0 = '0' then
	state1 <= STATE_had;
elsif b0 = '0' then
state1 <= STATE_xnot;
elsif c0 = '0' then
	state1 <= STATE_knot;
end if;

when others => null;
end case;
end if;
end process square;

end beh;