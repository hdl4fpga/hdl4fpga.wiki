entity scopeio
==============

.. image:: ./svg/scopeio.svg

Ports
-----

============ ==== ================ ================================
Port              Mode Type              Description
============ ==== ================ ================================
si_clk       in   std_logic        Serial input clock
si_frm       in   std_logic        Serial input frame
si_irdy      in   std_logic_vector Serial input initiatior ready 
si_data      in   std_logic_vector Serial input data 
so_clk       in   std_logic        Serial output clock
so_frm       in   std_logic        Serial output frame
so_irdy      in   std_logic_vector Serial output initiatior ready 
so_data      in   std_logic_vector Serial output data 
input_clk    in   std_logic        Input Channel Clocks
input_ena    in   std_logic        Input Channel Enable
input_data   in   std_logic_vector Input Channel Samples
video_clk    in   std_logic        Video Clock
video_pixel  out  std_logic_vector Video Pixel
video_vsync  out  std_logic        Video Vertical Sync
video_hsync  out  std_logic        Video Horizontal Sync
video_blank  out  std_logic        Video Blank
video_sync   out  std_logic        Video Sync
============ ==== ================ ================================

