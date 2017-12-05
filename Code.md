library IEEE;
use IEEE.STD_LOGIC_1164.ALL;
use IEEE.STD_LOGIC_UNSIGNED.ALL;
use IEEE.NUMERIC_STD.ALL;

entity speed is
    Port ( CLK : in  STD_LOGIC;
           RST, ac28,c,d,e,f : in  STD_LOGIC;
			  h1a,h1b,h1c,h1d,h1e,h1f,h1g : out  STD_LOGIC;
           HSYNC : out  STD_LOGIC;
           VSYNC, vgaclk : out  STD_LOGIC;
           RGB : out  STD_LOGIC_VECTOR (2 downto 0));
end speed;

architecture Behavioral of speed is

type state_type is (STATE_A, STATE_B, STATE_C,STATE_D, STATE_A1, STATE_A2, STATE_B1, STATE_B2,STATE_C1,STATE_C2,
STATE_D1,STATE_D2,STATE_E1,STATE_E2,STATE_F1,STATE_F2,STATE_F3,STATE_4A1, STATE_4A2, STATE_4B1, STATE_4B2,STATE_4C1,STATE_4C2,STATE_4D1,STATE_4D2,STATE_4E1,STATE_4E2,STATE_4F1,STATE_4F2);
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
	signal counter2 : integer := 0;
begin


clk_div:process(CLK)
begin
	if(CLK'event and CLK = '1')then
		clk25 <= not clk25;
	end if;
end process;

process(CLK)
begin
if RST = '1' or ac28 = '0' then
counter2 <= 0; 
elsif CLK'event and CLK = '1' then 
if counter2 < 149999999 then
counter2 <= counter2 + 1;
else
counter2 <= 0;
		end if;
end if;
end process;
process(counter2)
begin
if counter2 >= 100000000 then
a <= '1';
b <= '1';
elsif (counter2 >= 99999999 or counter2 <= 50000000) then
a <= '0';
b <= '1';
elsif counter2 >= 49999999 then
a <= '1';
b <= '0';
end if;
end process;
h1a <= (a xor b);
h1b <= (( a xnor b) or (not a and b));
h1c <= (( a or b) and (not a and not b));
h1d <= ( a xor b);
h1e <= ( a and b);
h1f <= ( a and not b);
h1g <= ( a or b);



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


Beast:process(RST,clkb,yeet1,yeet)
begin  
	if(RST = '1') then
		yeet <= 110;
		yeet1 <= 135;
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
			if (yeet1 = 135) then
			state <= STATE_A;
			end if;
		when others => null;
		end case;
	end if;
end process Beast;


H_right:process(CLK_1Hz, RST,vtop,hright,hleft,vbottom,yeet1,yeet)
begin
	if(RST = '1') or (hleft = 1) then
		hright <= 638;
		hleft <= 613;
	elsif(CLK_1Hz'event and CLK_1Hz = '1')then
		if (hright = HD) then
			hright <= 60;
				hleft <= 10;
		elsif (c = '0' and (not e = '0')) then
			hright <= hright + 7;
			hleft <= hleft + 7;
			elsif (e = '0' and (not c = '0')) then
			hright <= hright - 7;
			hleft <= hleft - 7;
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

--Moving Up and Down
V_bottom:process(CLK_1Hz, RST,vtop,hright,hleft,vbottom,yeet1,yeet)
begin
	if(RST = '1') or (vtop = 1) then
		vtop <= 453;
		vbottom <= 478;
	elsif(CLK_1Hz'event and CLK_1Hz = '1')then
		if (vbottom = VD) then
			vtop <=10;
			vbottom <= 60;
			elsif (d = '0' and (not f = '0')) then
			if ((vtop <=350 and vtop >= 300) and ((hleft >=60 and hleft <=639) or (hright >=60 and hright <=639)))then
			vtop <= vtop + 0;
			vbottom <= vbottom + 0;
			else
			vtop <= vtop - 7;
			vbottom <= vbottom - 7;
		end if;
			elsif (f = '0' and (not d = '0')) then
			if ((vbottom <=350 and vbottom >= 300) and ((hleft >=60 and hleft <=639) or (hright >=60 and hright <=639)))then
			vtop <= vtop + 0;
			vbottom <= vbottom + 0;
			else
			vtop <= vtop + 7;
			vbottom <= vbottom + 7;
		end if;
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


draw:process(clk25, RST, hPos, vPos, videoOn,alpha,beta,vtop,hright,hleft,vbottom,yeet1,yeet)
begin
	if(RST = '1')then
		RGB <= "000";
	elsif(clk25'event and clk25 = '1')then
		if(videoOn = '1')then
			if (ac28 = '1' and((hPos >= hleft and hPos <= hright) AND (vPos >= vtop and vPos <= vbottom)))then
				RGB <= "010";
			   
				elsif (ac28 = '1' and((hPos >= 40 and hPos <= 639) AND (vPos >= 335 and vPos <= 360)))then -- Yellow Box 1
				RGB <= "110";
				elsif (ac28 = '1' and((hPos >= 514 and hPos <= 539) AND (vPos >= 400 and vPos <= 479)))then -- Yellow Box 2
				RGB <= "110";
				elsif (ac28 = '1' and((hPos >= 449 and hPos <= 474) AND (vPos >= 360 and vPos <= 439)))then -- Yellow Box 3
				RGB <= "110";
				elsif (ac28 = '1' and((hPos >= 384 and hPos <= 409) AND (vPos >= 400 and vPos <= 479)))then -- Yellow Box 4
				RGB <= "110";
				elsif (ac28 = '1' and((hPos >= 179 and hPos <= 344) AND (vPos >= 400 and vPos <= 439)))then -- Yellow Box 5
				RGB <= "110";
				elsif (ac28 = '1' and((hPos >= 114 and hPos <= 139) AND (vPos >= 360 and vPos <= 439)))then -- Yellow Box 6
				RGB <= "110";
				elsif (ac28 = '1' and((hPos >= 0 and hPos <= 74) AND (vPos >= 400 and vPos <= 479)))then -- Yellow Box 7
				RGB <= "110";
				elsif (ac28 = '1' and((hPos >= 0 and hPos <= 40) AND (vPos >= 100 and vPos <= 295)))then -- Yellow 8
				RGB <= "110";
				elsif (ac28 = '1' and((hPos >= 0 and hPos <= 599) AND (vPos >= 100 and vPos <= 125)))then -- Yellow 9
				RGB <= "110";
				elsif (ac28 = '1' and((hPos >= 80 and hPos <= 120) AND (vPos >= yeet and vPos <= yeet1)))then -- Red Box 1
				RGB <= "100";
				elsif (ac28 = '1' and((hPos >= 230 and hPos <= 275) AND (vPos >= yet and vPos <= yet1)))then -- Red Box 2
				RGB <= "100";
				else
				RGB <= "000";
			end if;
		else
			RGB <= "000";
		end if;
	end if;
end process;
end Behavioral;