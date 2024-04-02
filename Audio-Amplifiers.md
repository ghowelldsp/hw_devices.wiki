# STA350BW Amplifier

## Info

Product page: [sta350bw](https://www.st.com/en/audio-ics/sta350bw.html)

## Examples

### STM32F401RE Example

This example demonstrates the usage of the STA350BW amplifier [Nucleo Sound Terminal](https://www.st.com/en/audio-ics/sta350bw.html) expansion board attached to a [Nucleo STM32F401RE](https://www.st.com/en/evaluation-tools/nucleo-f401re.html) board. 

The project sets up the I2S drivers, using the CubeMX GUI environment, to transmit stereo data to the amplifier at a rate of 48kHz, 24bit. The audio is created using the createTestAudio python script and limited to 0.4 seconds long given the limited memory space on the device. A callback is used to shift through the audio test buffer.

A basic performance measure of the callback is calculated using the systick timer. To connect to UART use
``` bash
screen /dev/tty.{deviceName} 115200
```