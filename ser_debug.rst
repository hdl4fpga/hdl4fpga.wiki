Description
===========

It prints a stream of data on the display as a hexadecimal digits. A new digit is displayed after receiving 8 bits of data. *ser_frm* bounds the data frame, *ser_irdy* acknowledges when data is valid on *ser_data*. Each time a new frame starts, a blank is added to the end to separate them. 

.. image:: https://user-images.githubusercontent.com/11544121/170879901-d5fbdc60-808b-4681-ab11-79965fbdae01.jpg

The image above a shows serial data bit streaming coming from the sample data bit of a UART. In this case, the *uart_frm* indicates a valid frame of data and *uart_rxdv* tells when the data bit is valid on *uart_rxd*.

```vhdl
dut_b : block

	constant uart_xtal : natural := natural(videodot_freq);

	constant baudrate  : natural := 3000000;

	signal uart_frm    : std_logic;:
	signal uart_rxdv   : std_logic;
	signal uart_rxd    : std_logic_vector(0 to 0);

begin

	ser_clk <= video_clk;

	uartrx_e : entity hdl4fpga.uart_rx
	generic map (
		baudrate => baudrate,
		clk_rate => uart_xtal)
	port map (
		uart_rxc  => ser_clk,
		uart_sin  => ftdi_txd,
		uart_frm  => uart_frm,
		uart_rxd  => uart_rxd(0),
		uart_rxdv => uart_rxdv);

	ser_frm  <= uart_frm;
	ser_irdy <= uart_rxdv;
	ser_data <= uart_rxd;

end block;

ser_debug_e : entity hdl4fpga.ser_debug
generic map (
	timing_id       => video_tab(video_mode).mode,
	red_length      => 5,
	green_length    => 6,
	blue_length     => 5)
port map (
	ser_clk         => ser_clk, 
	ser_frm         => ser_frm, 
	ser_irdy        => ser_irdy, 
	ser_data        => ser_data, 
	
	video_clk       => video_clk,
	video_shift_clk => video_shift_clk,
	video_hzsync    => video_hzsync,
	video_vtsync    => video_vtsync,
	video_pixel     => video_pixel,
	dvid_crgb       => dvid_crgb);
```