# JUKEBOX ENHANCEMENT

## Authors

- **Carlos Navarro Juan**

## Project Description

The Jukebox project is a multifunctional system that combines user interaction, serial communication, and sound playback while aiming to use energy efficiently. The initial goal is to play music at the press of a button while keeping power consumption low.

The project is developed in five versions, each adding new functionality:

- **Version 1:** Add a button to control song playback through a buzzer. This includes defining a state machine in the common layer, implementing the hardware port, and handling interrupts.
- **Version 2:** Implement USART functionality for serial communication.
- **Version 3:** Implement the buzzer, which is essential for the Jukebox to play music.
- **Version 4:** Integrate the software components and improve energy efficiency.
- **Version 5:** Add software features of the students’ choice. In this project, we added several features to improve the Jukebox.

Add a cover image **that you own** here, such as a photo of the final setup or an oscilloscope screenshot.

**Save images in `docs/assets/imgs/` and include them in this document as follows:**

```markdown
![Oscilloscope screenshot](docs/assets/imgs/captura.bmp)

![Final setup](docs/assets/imgs/montaje.jpeg)
```

**Add a link to a public video that you own. The video should demonstrate the project and explain the features implemented in Version 5.**

## Version 1

Version 1 focuses on the initial implementation of the Jukebox and its user button. The button lets users turn the device on or off and change songs.

The button code is divided into two parts: **COMMON** and **PORT**. The common layer describes the finite state machine (FSM), while the port layer handles the system hardware.

### COMMON

The common layer defines the FSM and its states:

- **BUTTON_RELEASED:** Initial state. The FSM checks whether the button has been pressed.
- **BUTTON_PRESSED_WAIT:** Waits for the debounce period.
- **BUTTON_PRESSED:** The button press has been confirmed.
- **BUTTON_RELEASED_WAIT:** Waits for the debounce period after the button is released.

The FSM defines the transitions needed for the button to work correctly. Its functions include `check_button_pressed()` to check whether the button is pressed, `do_store_tick_pressed()` to record the button press time, `check_button_released()` to check whether the button has been released, and `do_set_duration()` to store how long the button was pressed.

### PORT

The port layer implements the code for the hardware. It creates an array of buttons and uses functions such as `port_button_init()` to initialize them, `port_button_is_pressed()` to check their state, and `port_button_get_tick()` to get the press time.

In `interr.c`, the `EXTI15_10_IRQHandler` function handles button interrupts.

## Version 2

Version 2 implements USART functionality for serial communication between the microcontroller and other devices, such as computers. The USART must be configured with PB10 for transmission and PC11 for reception. Pull-ups are enabled on both pins, and the baud rate is set to 9600 baud, among other settings.

### COMMON

The common layer implements the FSM, with the states **WAIT_DATA** and **SEND_DATA**. These states handle data transmission and reception. The FSM functions process received data and send the required data.

### PORT and Hardware Setup

The port layer adapts the communication logic to the available hardware. `port_usart` enables the necessary transmit and receive interrupts. It also provides functions such as `store_Data`, which stores outgoing data in a buffer, and `write_data`, which writes data to the USART output.

In `interr.c`, the `USART3_IRQHandler` function handles communication interrupts and clears the register at the end of the function.

For the hardware setup, make sure that both the microcontroller and the USART are powered and connected.

## Version 3

Version 3 implements the buzzer, which plays the songs defined in `melodies.c`. It uses pin PA6 and timers 2 and 3, each for a different purpose.

A note is played using a periodic signal at a specific frequency. That frequency determines the musical note, and the signal is generated as digital PWM.

### COMMON

As in the previous versions, the project has a common FSM layer and a hardware-specific port layer. The FSM uses check and do functions and defines these states:

- **WAIT START**
- **WAIT NOTE**
- **PLAY NOTE**
- **PAUSE NOTE**
- **WAIT MELODY**

### PORT and Hardware Setup

The port layer declares an array of buzzers and implements their hardware-specific behavior. Functions include `port_buzzer_set_note_duration()` to set the note duration and `port_buzzer_set_note_frequency()` to set its frequency.

Additional functions initialize or stop the buzzer, configure the channel, and handle the end-of-note interrupt. The `interr.c` file implements `TIM2_IRQHandler()` to handle buzzer interrupts.

Connect the buzzer to the microcontroller so it can receive the playback signals.

## Version 4

Version 4 adds low-power modes to improve energy efficiency. It also integrates the components developed in the previous versions—the button, USART, and buzzer—into a central state machine.

### COMMON

The FSM defines these states:

- **OFF**
- **START_UP**
- **WAIT_COMMAND**
- **SLEEP_WHILE_ON**
- **SLEEP_WHILE_OFF**

The system enters **SLEEP_WHILE_ON** when all component FSMs are inactive while the device is on. **SLEEP_WHILE_OFF** works similarly when the device is off. The SysTick is disabled in these states to prevent unnecessary wake-ups.

The inactive states for the component FSMs are **BUTTON_RELEASED** for the button, **WAIT_DATA** for the USART, and **PLAY_NOTE** when the buzzer is the only active component.

### INTEGRATION

The Jukebox FSM acts as the central controller. In `main.c`, the components are created and then triggered with `fire` inside an infinite loop. They are destroyed afterward.

## Version 5

Version 5 adds five software features.

### 1. Command to Play the Previous Song

We implemented `_set_before_song()` to play the previous song. The function loops through the songs in `melodies.c` to determine how many songs are available and identify the one before the current song. Its index is then used to select the song to play.

We also modified `_execute_command()` so the Jukebox recognizes the `before` command:

```c
else if (strcmp(p_command, "before") == 0) {
    _set_before_song(p_fsm_jukebox);
    return;
}
```

### 2. Command to Play the Longest Song

The `longest` command plays the longest song. The `_set_longest_song()` function checks all available songs, finds the one with the greatest length, and stores its index so it can be selected for playback.

We added this condition to `_execute_command()`:

```c
else if (strcmp(p_command, "longest") == 0) {
    _set_longest_song(p_fsm_jukebox);
    return;
}
```

### 3. Command to Play the Shortest Song

The `shortest` command plays the shortest available song. The `_set_shortest_song()` function checks all songs to find the one with the smallest length. It also checks that a song’s length is greater than zero to avoid potential issues.

We added this condition to `_execute_command()`:

```c
else if (strcmp(p_command, "shortest") == 0) {
    _set_shortest_song(p_fsm_jukebox);
    return;
}
```

### 4. Command to List All Songs

The `album()` function returns a list of all the songs in `melodies.c` and prints their names to the console.

We modified `_execute_command()` to recognize the `album` command and call `album()`.

### 5. Add Songs to `melodies.c`

We added three songs to `melodies.c`, giving users more music to play. The songs are from *Harry Potter*, *Star Wars*, and *Titanic*. We used the sheet music and timings for each song to create new arrays in `melodies.c` for playback.
