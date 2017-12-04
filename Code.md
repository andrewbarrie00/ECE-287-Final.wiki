`library IEEE;
use IEEE.STD_LOGIC_1164.ALL;
use IEEE.STD_LOGIC_UNSIGNED.ALL;
use IEEE.NUMERIC_STD.ALL;

-- Uncomment the following library declaration if instantiating
-- any Xilinx primitives in this code.
--library UNISIM;
--use UNISIM.VComponents.all;

entity speed is
    Port ( CLK, CLK1 : in  STD_LOGIC;
           RST, ac28,c,d,e,f : in  STD_LOGIC;
			  h1a,h1b,h1c,h1d,h1e,h1f,h1g,h2a,h2b,h2c,h2d,h2e,h2f,h2g,led1 : out  STD_LOGIC;
           HSYNC : out  STD_LOGIC;
           VSYNC, vgaclk : out  STD_LOGIC;
           RGB : out  STD_LOGIC_VECTOR (2 downto 0));
end speed;

architecture Behavioral of speed is

type state_type is (STATE_A, STATE_B, STATE_C,STATE_D, STATE_A1, STATE_A2, STATE_B1, STATE_B2,STATE_C1,STATE_C2,
STATE_D1,STATE_D2,STATE_E1,STATE_E2,STATE_F1,STATE_F2,STATE_F3,STATE_4A1, STATE_4A2, STATE_4B1, 
  STATE_4B2,STATE_4C1,STATE_4C2,STATE_4D1,STATE_4D2,STATE_4E1,STATE_4E2,STATE_4F1,STATE_4F2);
   signal state : state_type := STATE_A;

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
	signal hright : integer := 638;
	signal hleft : integer := 10;
	signal vbottom : integer := 478;
	signal vtop : integer := 10;
	signal vPos : integer := 0;
	signal alpha : integer := 167;
	signal beta : integer := 217;
	signal yeet : integer := 260;
	signal yeet1 : integer := 285;
	signal yet : integer := 490;
	signal yet1 : integer := 540;
	signal CLK_1HZ : std_logic ;
	signal counter : std_logic_vector(24 downto 0);
	signal CLKb : std_logic ;
	signal counterb : std_logic_vector(24 downto 0);
	signal videoOn : std_logic := '0';
	signal a : std_logic := '1';
	signal b : std_logic := '1';
	signal c1 : std_logic := '1';
	signal d1 : std_logic := '1';
	signal a2 : std_logic := '1';
	signal b2 : std_logic := '1';
	signal c2 : std_logic := '1';
	signal d2 : std_logic := '1';
	signal counter2 : integer := 49999999;
	signal counter3 : integer := 49999999;
begin

process(CLK)
begin
if RST = '1' or ac28 = '0' then
counter2 <= 49999999; 
elsif CLK'event and CLK = '1' then 
if counter2 < 550000000 then
counter2 <= counter2 + 1;
else
counter2 <= 49999999;
		end if;

end if;
end process;

process(CLK)
begin
if RST = '1' or ac28 = '0' then
counter3 <= 49999999; 
elsif CLK'event and CLK = '1' then 
if counter3 < 3599999999 then
counter3 <= counter3 + 1;
else
counter3 <= 49999999;
		end if;

end if;
end process;
process(counter2)
begin
if counter2 <= 99999999 then --9
d1 <= '1';
c1 <= '0';
b <= '0';
a <= '1';
elsif (counter2 <= 149999999) then --or counter2 >= 100000000) then --8
d1 <= '0';
c1 <= '0';
b <= '0';
a <= '1';
elsif (counter2 <= 199999999) then --or counter2 >= 150000000) then --7
d1 <= '1';
c1 <= '1';
b <= '1';
a <= '0';
elsif (counter2 <= 249999999) then --or counter2 >= 200000000) then --6
d1 <= '0';
c1 <= '1';
b <= '1';
a <= '0';
elsif (counter2 <= 299999999) then --or counter2 >= 250000000) then --5
d1 <= '1';
c1 <= '0';
b <= '1';
a <= '0';
elsif (counter2 <= 349999999) then --or counter2 >= 300000000) then --4
d1 <= '0';
c1 <= '0';
b <= '1';
a <= '0';
elsif (counter2 <= 399999999) then --or counter2 >= 350000000) then --3
d1 <= '1';
c1 <= '1';
b <= '0';
a <= '0';
elsif (counter2 <= 449999999)  then--or counter2 >= 400000000) then --2
d1 <= '0';
c1 <= '1';
b <= '0';
a <= '0';
elsif (counter2 <= 499999999) then --or counter2 >= 450000000) then --1
d1 <= '1';
c1 <= '0';
b <= '0';
a <= '0';
elsif counter2 >= 500000000 then --0 149999999
d1 <= '0';
c1 <= '0';
b <= '0';
a <= '0';
end if;
end process;

process(counter3)
begin
if counter3 <= 549999999 then --5
d2 <= '1';
c2 <= '0';
b2 <= '1';
a2 <= '0';
elsif (counter3 <= 1049999999) then 
d2 <= '0';
c2 <= '0';
b2 <= '1';
a2 <= '0';
elsif (counter3 <= 1549999999) then
d2 <= '1';
c2 <= '1';
b2 <= '0';
a2 <= '0';
elsif (counter3 <= 2099999999) then 
d2 <= '0';
c2 <= '1';
b2 <= '0';
a2 <= '0';
elsif (counter3 <= 2549999999) then 
d2 <= '1';
c2 <= '0';
b2 <= '0';
a2 <= '0';
elsif (counter3 >= 3099999999) then 
d2 <= '0';
c2 <= '0';
b2 <= '0';
a2 <= '0';

end if;
end process;
h1a<= (NOT a AND NOT b AND NOT c1 AND d1) OR (NOT a AND b AND NOT c1 AND NOT d1) OR (a AND b AND NOT c1 AND d1) OR (a AND NOT b AND c1 AND d1);
h1b<= (NOT a AND b AND NOT c1 AND d1) OR (a AND b AND NOT c1 AND NOT d1) OR (a AND b AND c1) OR (a AND c1 AND d1) or (NOT a AND b AND c1 AND NOT d1);
h1c<= (NOT a AND NOT b AND c1 AND NOT d1) OR (a AND b AND NOT c1 AND NOT d1) OR (a AND b AND c1);
h1d<= (NOT a AND NOT b AND NOT c1 AND d1) OR (NOT a AND b AND NOT c1 AND NOT d1) OR (a AND NOT b AND c1 AND NOT d1) OR (b AND c1 AND d1);
h1e<= (NOT a AND d1) OR (NOT b AND NOT c1 AND d1) OR (NOT a AND b AND NOT c1);
h1f<= (a AND b AND NOT c1 AND d1) OR (NOT a AND NOT b AND d1) OR (NOT a AND c1 AND d1) OR (NOT a AND NOT b AND c1);
h1g<= (NOT a AND NOT b AND NOT c1) OR (a AND b AND NOT c1 AND NOT d1) OR (NOT a AND b AND c1 AND d1);

h2a<= (NOT a2 AND NOT b2 AND NOT c2 AND d2) OR (NOT a2 AND b2 AND NOT c2 AND NOT d2) OR (a2 AND b2 AND NOT c2 AND d2) OR (a2 AND NOT b2 AND c2 AND d2);
h2b<= (NOT a2 AND b2 AND NOT c2 AND d2) OR (a2 AND b2 AND NOT c2 AND NOT d2) OR (a2 AND b2 AND c2) OR (a2 AND c2 AND d2) or (NOT a2 AND b2 AND c2 AND NOT d2);
h2c<= (NOT a2 AND NOT b2 AND c2 AND NOT d2) OR (a2 AND b2 AND NOT c2 AND NOT d2) OR (a2 AND b2 AND c2);
h2d<= (NOT a2 AND NOT b2 AND NOT c2 AND d2) OR (NOT a2 AND b2 AND NOT c2 AND NOT d2) OR (a2 AND NOT b2 AND c2 AND NOT d2) OR (b2 AND c2 AND d2);
h2e<= (NOT a2 AND d2) OR (NOT b2 AND NOT c2 AND d2) OR (NOT a2 AND b2 AND NOT c2);
h2f<= (a2 AND b2 AND NOT c2 AND d2) OR (NOT a2 AND NOT b2 AND d2) OR (NOT a2 AND c2 AND d2) OR (NOT a2 AND NOT b2 AND c2);
h2g<= (NOT a2 AND NOT b2 AND NOT c2) OR (a2 AND b2 AND NOT c2 AND NOT d2) OR (NOT a2 AND b2 AND c2 AND d2);

led1 <= NOT a2 AND NOT b2 AND NOT c2 AND NOT d2;

end Behavioral;


`