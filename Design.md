Top Level Block Diagram Maze: 
https://drive.google.com/file/d/1cuDY3SNCnqf3y33zz41LNI-nJ7HBrMME/view?usp=sharing
INPUT
CLK:The internal clock associated with the counter.
RST: Input from a switch on DE2-115, resets the display to the original state.
ac28: Displays signals on the monitor
c d e f: Input from user using Keys0-3 that navigates the green block, vertically and horizontally. 

OUTPUT:
h1a-f: Equation that displays the hex on DE2-115.
H/VSYNC: Outputs the counter location within the monitor horizontally and vertically. 
vgaclk: Synchronizes the vga counter. 
RGB: Colors displayed on the monitor.

Top Level Block Diagram BQC: 
https://drive.google.com/file/d/1T4v47DVNgE5zW0-vwuQpU5IpnqVMEdCB/view?usp=sharing
INPUT
CLK:The internal clock associated with the counter.
rst: Input from a switch on DE2-115, resets the display to the original state.
reset: Resets the quantum computer.
ac28: Displays signals on the monitor
a b c w: A B C signals which gates being used while W displays what qubit its on.

OUTPUT:
w1 x1 y1 z1: Displays the gates being used on the monitor. 
H/VSYNC: Outputs the counter location within the monitor horizontally and vertically. 
red: Controls for keys.
vgaclk: Synchronizes the vga counter. 
RGB: Colors displayed on the monitor.
