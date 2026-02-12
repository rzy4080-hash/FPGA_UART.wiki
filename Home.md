# 串口的收发

## [点击查看串口发送代码](https://github.com/rzy4080-hash/FPGA_UART/blob/main/USART_MAX/USART_MAX.srcs/sources_1/new/USART_MAX.v)

### 使用说明：
### data_in负责数据的发送，此处数据可以实时修改。
### start需要发送时我们需要向该模块输入至少为一个时钟周期的脉冲，即可发送当前data_in中的数据。
### ready在正在发送时失能，在完成发送时使能，所以在发送时使能start信号时，需要判断ready是否使能。


# 串口的接收

## [点击查看串口接收代码](https://github.com/rzy4080-hash/FPGA_UART/blob/main/USART_RX_MAX/USART_RX_MAX.srcs/sources_1/new/USART_RX.v)

###使用说明：
### rx_data：在使能接受时，里面保存的时上一次接收完成的结果，仅当一轮接收完成后更新。在不处于使能接收状态时则全部为零。
### rx_en：使能时可接收。失能接收时输出数据为零。
### rx_idle：是否处于空闲状态，在接收正在进行时失能，在接收间隔时使能。
###  rx_ready：单次接收完成时，发送一个时钟周期的脉冲。