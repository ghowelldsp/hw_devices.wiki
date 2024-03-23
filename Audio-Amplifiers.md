# STA350BW Amplifier

## Info

Product page: [sta350bw](https://www.st.com/en/audio-ics/sta350bw.html)

## Examples

### STM32F401RE Example

This example demonstrates the usage of the sta350bw amplifier with a Nucleo STM32F401RE board. The project sets up the I2S drivers, using the CubeMX Gui environment, to transmit stereo data to the amplifier at a rate of 48kHz. The audio is created using the createTestAudio python script and limited to 0.4 seconds long given the limited memory space on the device. A callback is used to shift through the whole sample of audio, where the sysTick has been enabled to provide a measure of performance, with the messages output over Uart.