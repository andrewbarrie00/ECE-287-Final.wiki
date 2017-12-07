library IEEE;
use IEEE.STD_LOGIC_1164.ALL;
use IEEE.STD_LOGIC_UNSIGNED.ALL;
use IEEE.NUMERIC_STD.ALL;

-- Uncomment the following library declaration if instantiating
-- any Xilinx primitives in this code.
--library UNISIM;
--use UNISIM.VComponents.all;

entity speed1 is
    Port ( CLK : in  STD_LOGIC;
           RST, ac28,c,d,e,f : in  STD_LOGIC;
			  h1a,h1b,h1c,h1d,h1e,h1f,h1g : out  STD_LOGIC;
           HSYNC : out  STD_LOGIC;
           VSYNC, vgaclk : out  STD_LOGIC;
           RGB : out  STD_LOGIC_VECTOR (2 downto 0));
end speed1;

architecture Behavioral of speed1 is

type state_type is (STATE_A, STATE_B, STATE_C,STATE_D, STATE_A1, STATE_A2, STATE_B1, STATE_B2,STATE_C1,STATE_C2,
STATE_D1,STATE_D2,STATE_E1,STATE_E2,STATE_F1,STATE_F2,STATE_F3,STATE_4A1, STATE_4A2, STATE_4B1, STATE_4B2,STATE_4C1,STATE_4C2,STATE_4D1,STATE_4D2,STATE_4E1,STATE_4E2,STATE_4F1,STATE_4F2);
signal state : state_type := STATE_A;
type state_type1 is (STATE_C, STATE_D); 
signal state1 : state_type1 := STATE_C;
type state_type2 is (STATE_E, STATE_F); 
signal state2 : state_type2 := STATE_E;
type state_type4 is (STATE_G, STATE_H); 
signal state4 : state_type4 := STATE_G;
type state_type3 is (STATE_AA, STATE_BB, STATE_CC); 
signal state3 : state_type3 := STATE_AA;
type state_typeI is (STATE_J, STATE_I); 
signal stateI : state_typeI := STATE_I;
type state_typeK is (STATE_L, STATE_K); 
signal stateK : state_typeK := STATE_K;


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
	signal hleft : integer := 618;
	signal vbottom : integer := 478;
	signal vtop : integer := 458;
	signal vPos : integer := 0;
	signal alpha : integer := 400;
	signal beta : integer := 439;
	signal yeet : integer := 260;
	signal yeet1 : integer := 285;
	signal yet : integer := 255;
	signal yet1 : integer := 280;
	signal yt : integer := 110;
	signal yt1 : integer := 150;
	signal yeeet : integer := 460;
	signal yeeet1 : integer := 500;
	signal CLK_1HZ : std_logic ;
	signal counter : std_logic_vector(24 downto 0);
	signal CLKb : std_logic ;
	signal counterb : std_logic_vector(24 downto 0);
	signal videoOn : std_logic := '0';
	signal a : std_logic := '1';
	signal b : std_logic := '1';
	signal c1 : std_logic := '1';
	signal d1 : std_logic := '1';
	signal win : std_logic := '0';
	signal win2 : std_logic := '1';
	signal counter2 : integer := 0;
	signal yt2 : integer := 110;
	signal yt22 : integer := 150;
	signal yeeet2 : integer := 560;
	signal yeeet21 : integer := 600;
begin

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

clk_div:process(CLK)
begin
	if(CLK'event and CLK = '1')then
		clk25 <= not clk25;
	end if;
end process clk_div;
vgaclk <= clk25;






process(CLK)
begin
if CLK'event and CLK = '1' then 
if counter < "0001001100010010110100000" then
counter <= counter + 1;
else
CLK_1Hz <= not CLK_1Hz;
counter <= (others => '0');
		end if;
end if;
end process;

process(CLK,counterb)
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

B5:process(RST,clkb,yeet1,yeet)
begin  
	if(RST = '1') then
		alpha <= 400;
		beta <= 439;
		elsif (CLKb'event and CLKb= '1') and (ac28 = '1' and(((hleft <= 344 and hleft >= 179) or (hright <= 344 and hright >= 179)) AND ((vtop >= 400 and vtop <= 439) or(vbottom >= 400 and vbottom <= 439)))) then
		alpha <= 440;
		beta <= 479;
	end if;
end process B5;

Beast:process(RST,clkb,yeet1,yeet)
begin  
	if(RST = '1') then
		yeet <= 140;
		yeet1 <= 165;
		state <= STATE_A;
		elsif CLKb'event and CLKb= '1' then
		case state is
		when STATE_A =>
			yeet <= yeet + 10;
			yeet1 <= yeet1 + 10;
			if (yeet = 280) then
			state <= STATE_B;
			end if;
		when STATE_B =>
			yeet <= yeet - 10;
			yeet1 <= yeet1 - 10;
			if (yeet1 = 165) then
			state <= STATE_A;
			end if;
		when others => null;
		end case;
	end if;
end process Beast;

Beast1:process(RST,clkb,yet1,yet)
begin  
	if(RST = '1') then
		yet <= 255;
		yet1 <= 280;
		state1 <= STATE_C;
		elsif CLKb'event and CLKb= '1' then
		case state1 is
		when STATE_C =>
			yet <= yet - 10;
			yet1 <= yet1 - 10;
			if (yet1 = 160) then
			state1 <= STATE_D;
			end if;
		when STATE_D =>
			yet <= yet + 10;
			yet1 <= yet1 + 10;
			if (yet1 = 280) then
			state1 <= STATE_C;
			end if;
		when others => null;
		end case;
	end if;
end process Beast1;

Beast2:process(RST,clkb,yt1,yt)
begin  
	if(RST = '1') then
		yt <= 110;
		yt1 <= 150;
		state2 <= STATE_E;
		elsif CLKb'event and CLKb= '1' then
		case state2 is
		when STATE_E =>
			yt <= yt + 10;
			yt1 <= yt1 + 10;
			if (yt = 500) then
			state2 <= STATE_F;
			end if;
		when STATE_F =>
			yt <= yt - 10;
			yt1 <= yt1 - 10;
			if (yt = 110) then
			state2 <= STATE_E;
			end if;
		when others => null;
		end case;
	end if;
end process Beast2;

Beast3:process(RST,clkb,yeeet1,yeeet)
begin  
	if(RST = '1') then
		yeeet <= 460;
		yeeet1 <= 500;
		state4 <= STATE_G;
		elsif CLKb'event and CLKb= '1' then
		case state4 is
		when STATE_G =>
			yeeet <= yeeet - 10;
			yeeet1 <= yeeet1 - 10;
			if (yeeet = 110) then
			state4 <= STATE_H;
			end if;
		when STATE_H =>
			yeeet <= yeeet + 10;
			yeeet1 <= yeeet1 + 10;
			if (yeeet = 500) then
			state4 <= STATE_G;
			end if;
		when others => null;
		end case;
	end if;
end process Beast3;

BeastI:process(RST,clkb,yt22,yt2)
begin  
	if(RST = '1') then
		yt2 <= 110;
		yt22 <= 150;
		stateI <= STATE_I;
		elsif CLKb'event and CLKb= '1' then
		case stateI is
		when STATE_I =>
			yt2 <= yt2 + 10;
			yt22 <= yt22 + 10;
			if (yt2 = 600) then
			stateI <= STATE_J;
			end if;
		when STATE_J =>
			yt2 <= yt2 - 10;
			yt22 <= yt22 - 10;
			if (yt2 = 110) then
			stateI <= STATE_I;
			end if;
		when others => null;
		end case;
	end if;
end process BeastI;

BeastK:process(RST,clkb,yeeet21,yeeet2)
begin  
	if(RST = '1') then
		yeeet2 <= 560;
		yeeet21 <= 600;
		stateK <= STATE_K;
		elsif CLKb'event and CLKb= '1' then
		case stateK is
		when STATE_K =>
			yeeet2 <= yeeet2 - 10;
			yeeet21 <= yeeet21 - 10;
			if (yeeet2 = 50) then
			stateK <= STATE_L;
			end if;
		when STATE_L =>
			yeeet2 <= yeeet2 + 10;
			yeeet21 <= yeeet21 + 10;
			if (yeeet2 = 600) then
			stateK <= STATE_K;
			end if;
		when others => null;
		end case;
	end if;
end process BeastK;

--Moving Left and Right
H_right:process(CLK_1Hz, RST)
begin
	if(RST = '1') 
	or (ac28 = '1' and(((hleft <= 599 and hleft >= 0) or (hright <= 599 and hright >= 0)) AND ((vtop >= 100 and vtop <= 125) or(vbottom >= 100 and vbottom <= 125))))
	or (ac28 = '1' and(((hleft <= 639 and hleft >= 40) or (hright <= 639 and hright >= 40)) AND ((vtop >= 335 and vtop <= 360) or(vbottom >= 335 and vbottom <= 360))))
	or (ac28 = '1' and(((hleft <= 639 and hleft >= 330) or (hright <= 639 and hright >= 330)) AND ((vtop >= 180 and vtop <= 335) or(vbottom >= 180 and vbottom <= 335))))
	then
		hright <= 638;
		hleft <= 618;
	elsif(CLK_1Hz'event and CLK_1Hz = '1')  then
			if (c = '0' and (not e = '0')) and (hright <= 639) and win='0' then
			hright <= hright + 5;
			hleft <= hleft + 5;
			elsif (e = '0' and (not c = '0'))and (hleft >= 0) and win='0' then
			hright <= hright - 5;
			hleft <= hleft - 5;
			end if;
	end if;
end process;


--Moving Up and Down
V_bottom:process(CLK_1Hz, RST)
begin
	if(RST = '1')
	or (ac28 = '1' and(((hleft <= 599 and hleft >= 0) or (hright <= 599 and hright >= 0)) AND ((vtop >= 100 and vtop <= 125) or(vbottom >= 100 and vbottom <= 125))))
	or (ac28 = '1' and(((hleft <= 639 and hleft >= 40) or (hright <= 639 and hright >= 40)) AND ((vtop >= 335 and vtop <= 360) or(vbottom >= 335 and vbottom <= 360))))
	or (ac28 = '1' and(((hleft <= 639 and hleft >= 330) or (hright <= 639 and hright >= 330)) AND ((vtop >= 180 and vtop <= 335) or(vbottom >= 180 and vbottom <= 335))))
	then
		vtop <= 458;
		vbottom <= 478;
	elsif(CLK_1Hz'event and CLK_1Hz = '1') then
			if (d = '0' and (not f = '0')) and (vtop >=0)  and win='0'then
			vtop <= vtop - 5;
			vbottom <= vbottom - 5;
			elsif (f = '0' and (not d = '0'))and (vbottom <=479) and win='0' then
			vtop <= vtop + 5;
			vbottom <= vbottom + 5;
			end if;
end if;
end process;



draw:process(clk25, RST, hPos, vPos, videoOn,alpha,beta,vtop,hright,hleft,vbottom,yeet1,yeet)
begin
if(clk25'event and clk25 = '1') and(videoOn = '1')then
if(RST = '1') then
		win2<='1';
elsif CLK25'event and CLK25= '1' then
		
				if (ac28 = '1' and((hPos >= hleft and hPos <= hright) AND (vPos >= vtop and vPos <= vbottom))) and (win='0') then
				RGB <= "010";
				elsif (ac28 = '1' and((hPos >= 40 and hPos <= 639) AND (vPos >= 335 and vPos <= 360)))and (win='0') then -- Yellow Box 1
				RGB <= "110";
				elsif (ac28 = '1' and((hPos >= 330 and hPos <= 639) AND (vPos >= 180 and vPos <= 335)))and (win='0') then -- Yellow Box 1
				RGB <= "110";
				elsif (ac28 = '1' and((hPos >= 0 and hPos <= 599) AND (vPos >= 100 and vPos <= 125)))and (win='0') then -- Yellow Box 1
				RGB <= "110";
				
				elsif (ac28 = '1' and((hPos >= 80 and hPos <= 150) AND (vPos >= yeet and vPos <= yeet1)))and (win='0')then -- Red Box 1
				RGB <= "100";
				elsif (ac28 = '1' and((hPos >= 180 and hPos <= 275) AND (vPos >= yet and vPos <= yet1)))and (win='0')then -- Red Box 2
				RGB <= "100";
				elsif (ac28 = '1' and((hPos >= yt and hPos <= yt1) AND (vPos >= 75 and vPos <= 95)))and (win='0')then -- Red Box 3
				RGB <= "100";
				elsif (ac28 = '1' and((hPos >= yeeet and hPos <= yeeet1) AND (vPos >= 20 and vPos <= 55)))and (win='0')then -- Red Box 4
				RGB <= "100";
				elsif (ac28 = '1' and((hPos >= yt2 and hPos <= yt22) AND (vPos >= 410 and vPos <= 470)))and (win='0')then -- Red Box 5
				RGB <= "100";
				elsif (ac28 = '1' and((hPos >= yeeet2 and hPos <= yeeet21) AND (vPos >= 370 and vPos <= 400)))and (win='0')then -- Red Box 6
				RGB <= "100";
				elsif (ac28 = '1' and((hPos >= 0 and hPos <= 100) AND (vPos >= 0 and vPos <= 99)))and (win='0')then -- Green Box Top Left
				RGB <= "010";
				elsif (ac28 = '1' and((hPos >= 10 and hPos <= 30) AND (vPos >= 100 and vPos <= 200)))and (win='1')then -- W
				RGB <= "010";
				elsif (ac28 = '1' and((hPos >= 50 and hPos <= 70) AND (vPos >= 175 and vPos <= 200)))and (win='1')then -- W
				RGB <= "010";
				elsif (ac28 = '1' and((hPos >= 90 and hPos <= 110) AND (vPos >= 100 and vPos <= 200)))and (win='1')then -- W
				RGB <= "010";
				elsif (ac28 = '1' and((hPos >= 10 and hPos <= 110) AND (vPos >= 190 and vPos <= 200)))and (win='1')then -- W
				RGB <= "010";
				elsif (ac28 = '1' and((hPos >= 140 and hPos <= 160) AND (vPos >= 100 and vPos <= 200)))and (win='1')then -- I
				RGB <= "010";
				elsif (ac28 = '1' and((hPos >= 190 and hPos <= 210) AND (vPos >= 100 and vPos <= 200)))and (win='1')then -- N
				RGB <= "010";
				elsif (ac28 = '1' and((hPos >= 210 and hPos <= 220) AND (vPos >= 110 and vPos <= 160)))and (win='1')then -- N
				RGB <= "010";
				elsif (ac28 = '1' and((hPos >= 220 and hPos <= 230) AND (vPos >= 140 and vPos <= 190)))and (win='1')then -- N
				RGB <= "010";
				elsif (ac28 = '1' and((hPos >= 230 and hPos <= 250) AND (vPos >= 100 and vPos <= 200)))and (win='1')then -- N
				RGB <= "010";
				elsif (ac28 = '1' and((hPos >= 280 and hPos <= 300) AND (vPos >= 100 and vPos <= 200)))and (win='1')then --NN
				RGB <= "010";
				elsif (ac28 = '1' and((hPos >= 300 and hPos <= 310) AND (vPos >= 110 and vPos <= 160)))and (win='1')then -- NN
				RGB <= "010";
				elsif (ac28 = '1' and((hPos >= 310 and hPos <= 320) AND (vPos >= 140 and vPos <= 190)))and (win='1')then -- NN
				RGB <= "010";
				elsif (ac28 = '1' and((hPos >= 320 and hPos <= 340) AND (vPos >= 100 and vPos <= 200)))and (win='1')then -- NN
				RGB <= "010";
				elsif (ac28 = '1' and((hPos >= 370 and hPos <= 390) AND (vPos >= 100 and vPos <= 200)))and (win='1')then -- E
				RGB <= "010";
				elsif (ac28 = '1' and((hPos >= 370 and hPos <= 420) AND (vPos >= 100 and vPos <= 125)))and (win='1')then -- E
				RGB <= "010";
				elsif (ac28 = '1' and((hPos >= 370 and hPos <= 420) AND (vPos >= 143 and vPos <= 157)))and (win='1')then -- E
				RGB <= "010";
				elsif (ac28 = '1' and((hPos >= 370 and hPos <= 420) AND (vPos >= 175 and vPos <= 200)))and (win='1')then -- E
				RGB <= "010";
				elsif (ac28 = '1' and((hPos >= 450 and hPos <= 470) AND (vPos >= 100 and vPos <= 200)))and (win='1')then -- R
				RGB <= "010";
				elsif (ac28 = '1' and((hPos >= 450 and hPos <= 510) AND (vPos >= 100 and vPos <= 115)))and (win='1')then -- R
				RGB <= "010";
				elsif (ac28 = '1' and((hPos >= 450 and hPos <= 510) AND (vPos >= 135 and vPos <= 150)))and (win='1')then -- R
				RGB <= "010";
				elsif (ac28 = '1' and((hPos >= 490 and hPos <= 510) AND (vPos >= 100 and vPos <= 150)))and (win='1')then -- R
				RGB <= "010";
				elsif (ac28 = '1' and((hPos >= 500 and hPos <= 515) AND (vPos >= 150 and vPos <= 175)))and (win='1')then -- R
				RGB <= "010";
				elsif (ac28 = '1' and((hPos >= 505 and hPos <= 520) AND (vPos >= 175 and vPos <= 200)))and (win='1')then -- R
				RGB <= "010";
				else
				RGB <= "000";
				end if;
			
	end if;
end if;
end process;

winner:process(hleft)
begin
	if(ac28 = '1' and(((hleft <= 100 and hleft >=0) or (hright <= 100 and hright >= 0)) AND ((vtop >= 0 and vtop <= 99) or(vbottom >= 0 and vbottom <= 99)))) then
		win<='1';
		elsif win2='1' then
		win<='0';
	end if;
end process winner;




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


process(counter2)
begin
if counter2 <= 99999999 then --9
d1 <= '1';
c1 <= '0';
b <= '0';
a <= '1';
elsif (counter2 <= 149999999) then --8
d1 <= '0';
c1 <= '0';
b <= '0';
a <= '1';
elsif (counter2 <= 199999999) then --7
d1 <= '1';
c1 <= '1';
b <= '1';
a <= '0';
elsif (counter2 <= 249999999) then --6
d1 <= '0';
c1 <= '1';
b <= '1';
a <= '0';
elsif (counter2 <= 299999999) then --5
d1 <= '1';
c1 <= '0';
b <= '1';
a <= '0';
elsif (counter2 <= 349999999) then --4
d1 <= '0';
c1 <= '0';
b <= '1';
a <= '0';
elsif (counter2 <= 399999999) then --3
d1 <= '1';
c1 <= '1';
b <= '0';
a <= '0';
elsif (counter2 <= 449999999)  then--2
d1 <= '0';
c1 <= '1';
b <= '0';
a <= '0';
elsif (counter2 <= 499999999) then --1
d1 <= '1';
c1 <= '0';
b <= '0';
a <= '0';
elsif counter2 >= 500000000 then --0
d1 <= '0';
c1 <= '0';
b <= '0';
a <= '0';
end if;
end process;

h1a<= (NOT a AND NOT b AND NOT c1 AND d1) OR (NOT a AND b AND NOT c1 AND NOT d1) OR (a AND b AND NOT c1 AND d1) OR (a AND NOT b AND c1 AND d1);

h1b<= (NOT a AND b AND NOT c1 AND d1) OR (a AND b AND NOT c1 AND NOT d1) OR (a AND b AND c1) OR (a AND c1 AND d1) or (NOT a AND b AND c1 AND NOT d1);

h1c<= (NOT a AND NOT b AND c1 AND NOT d1) OR (a AND b AND NOT c1 AND NOT d1) OR (a AND b AND c1);

h1d<= (NOT a AND NOT b AND NOT c1 AND d1) OR (NOT a AND b AND NOT c1 AND NOT d1) OR (a AND NOT b AND c1 AND NOT d1) OR (b AND c1 AND d1);

h1e<= (NOT a AND d1) OR (NOT b AND NOT c1 AND d1) OR (NOT a AND b AND NOT c1);

h1f<= (a AND b AND NOT c1 AND d1) OR (NOT a AND NOT b AND d1) OR (NOT a AND c1 AND d1) OR (NOT a AND NOT b AND c1);

h1g<= (NOT a AND NOT b AND NOT c1) OR (a AND b AND NOT c1 AND NOT d1) OR (NOT a AND b AND c1 AND d1);

end Behavioral;