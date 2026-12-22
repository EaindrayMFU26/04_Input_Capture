# Timer input capture (set-up)

CubeMX set-up for measuring when a signal edge happens with a hardware timer: TIM2 channel 1 latches the counter
on each rising edge of PA0, the blue user button on the STM32F429I-DISC1.

| | |
|---|---|
| MCU | STM32F429ZI (CubeMX board STM32F429I-DISC1), 16 MHz from the internal oscillator |
| Timer | TIM2, prescaler 16000 (one tick about every millisecond), period 100000, TIM2 interrupt enabled |
| Capture | Channel 1, rising edge, direct input, no filter |
| Pin | PA0 (TIM2_CH1) |
| Tools | STM32CubeIDE, CubeMX 6.14, STM32Cube FW_F4 1.28.2 |

## Status

This commit holds the generated configuration only: `MX_TIM2_Init()` sets up the capture channel, but `main.c`
does not start it yet. To use it, call `HAL_TIM_IC_Start_IT(&htim2, TIM_CHANNEL_1);` in `USER CODE BEGIN 2` and
read `HAL_TIM_ReadCapturedValue(htim, TIM_CHANNEL_1)` in a `HAL_TIM_IC_CaptureCallback()`. The difference
between two captures is the time between two button presses in milliseconds.

## Run it

1. In STM32CubeIDE: File › Import › Existing Projects into Workspace, and select this folder.
2. Build and debug on the board.
