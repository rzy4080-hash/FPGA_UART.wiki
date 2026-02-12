# 串口的收发

## [点击查看串口发送代码](https://github.com/rzy4080-hash/FPGA_UART/blob/main/USART_MAX/USART_MAX.srcs/sources_1/new/USART_MAX.v)

### 使用说明：data_in负责数据的发送，此处数据可以实时修改。start需要发送时我们需要向该模块输入至少为一个时钟周期的脉冲，即可发送当前data_in中的数据。ready在正在发送时失能，在完成发送时使能，所以在发送时使能start信号时，需要判断ready是否使能。


# 串口的接收

## [点击查看串口接收代码](https://github.com/rzy4080-hash/FPGA_UART/blob/main/USART_RX_MAX/USART_RX_MAX.srcs/sources_1/new/USART_RX.v)

###