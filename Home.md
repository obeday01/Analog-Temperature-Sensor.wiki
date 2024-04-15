<h1 align="center">LM35 Analog Temperature Sensor</h1>
<h2> Overview </h2>
The LM35 is a widely used analog temperature sensor known for its simplicity, accuracy, and low cost. This sensor operates on the principle of linearly converting temperature into voltage, with a sensitivity of 10mV per degree Celsius. With a typical accuracy of ±0.5°C, the LM35 provides precise temperature readings suitable for various applications. This repository presents a comprehensive solution for interfacing with the LM35 sensor on an Arduino platform, leveraging the capabilities of the AVR toolchain for low-level embedded C programming.

<h2> Interfacing With Arduino </h2>

<h3> Materials </h3>
<ul>
    <li>LM35 Temperature Sensor</li>
    <li>Arduino Uno</li>
    <li>16x2 LCD</li>
    <li>LEDs (x8)</li>
    <li>10KΩ Potentiometer</li>
    <li>220Ω Resistors (x9)</li>
    <li>Wires</li>
</ul>

<h3> Wiring </h3>
<img src="https://github.com/obeday01/Analog-Temperature-Sensor/assets/95976933/3ca45dca-b8d9-48b2-8063-8232ee59faf1" alt="image">

<h3> Code Analysis </h3>
The LM35 is defined as follows:
<pre>
<code>#define TEMPERATURE_SENSOR_PIN PC0</code>
</pre>

<br></br>
Since the LM35 is an analog sensor, the analog signal from its output must be converted to a digital signal to be used by the Arduino as shown below: 
<pre>
<code>void init_ADC() {
    // Set reference voltage to AVCC with external capacitor at AREF pin.
    ADMUX |= (1 << REFS0);

    // Set ADC prescaler to 128 for 16MHz clock to get ADC clock of 125kHz.
    ADCSRA |= (1 << ADPS2) | (1 << ADPS1) | (1 << ADPS0);
    
    // Enable ADC.
    ADCSRA |= (1 << ADEN);
} </code>
</pre>

<pre>
<code>uint16_t read_ADC(uint8_t channel) {
    // Select ADC channel.
    ADMUX = (ADMUX & 0xF0) | (channel & 0x0F);

    // Start single conversion.
    ADCSRA |= (1 << ADSC);

    // Wait for conversion to complete.
    while (ADCSRA & (1 << ADSC));

    // Return ADC value.
    return ADC;
} </code>
</pre>

<br></br>
The LEDs are defined and initialized as follows:
<pre>
<code>#define GREEN_LED1_PIN PB0
#define GREEN_LED2_PIN PD7
#define GREEN_LED3_PIN PD6
#define YELLOW_LED1_PIN PC5
#define YELLOW_LED2_PIN PC4
#define YELLOW_LED3_PIN PC3
#define RED_LED1_PIN PC2
#define RED_LED2_PIN PC1 </code>
</pre>

<pre>
<code>void init_LEDs() {
    // Set LED pins as output.
    DDRB |= (1 << GREEN_LED1_PIN);
	DDRD |= (1 << GREEN_LED2_PIN) | (1 << GREEN_LED3_PIN);
    DDRC |= (1 << YELLOW_LED1_PIN) | (1 << YELLOW_LED2_PIN) | (1 << YELLOW_LED3_PIN) |
            (1 << RED_LED1_PIN) | (1 << RED_LED2_PIN);
} </code>
</pre>

<br></br>
The temperature reading from the LM35 sensor is displayed on the LCD screen and subsequent LEDs are illuminated to indicate an increase in temperature using the following logic:
<pre>
<code>void control_LEDs(double temperature) {
    // Control green LEDs.
    PORTB = (temperature >= 20) ? (PORTB | (1 << GREEN_LED1_PIN)) : (PORTB & ~(1 << GREEN_LED1_PIN));
    PORTD = (temperature >= 28) ? (PORTD | (1 << GREEN_LED2_PIN)) : (PORTD & ~(1 << GREEN_LED2_PIN));
    PORTD = (temperature >= 36) ? (PORTD | (1 << GREEN_LED3_PIN)) : (PORTD & ~(1 << GREEN_LED3_PIN));

    // Control yellow LEDs.
    PORTC = (temperature >= 44) ? (PORTC | (1 << YELLOW_LED1_PIN)) : (PORTC & ~(1 << YELLOW_LED1_PIN));
    PORTC = (temperature >= 52) ? (PORTC | (1 << YELLOW_LED2_PIN)) : (PORTC & ~(1 << YELLOW_LED2_PIN));
    PORTC = (temperature >= 60) ? (PORTC | (1 << YELLOW_LED3_PIN)) : (PORTC & ~(1 << YELLOW_LED3_PIN));

    // Control red LEDs.
    PORTC = (temperature >= 68) ? (PORTC | (1 << RED_LED1_PIN)) : (PORTC & ~(1 << RED_LED1_PIN));
    PORTC = (temperature >= 76) ? (PORTC | (1 << RED_LED2_PIN)) : (PORTC & ~(1 << RED_LED2_PIN));
} </code>
</pre>

<h2> Compiling the Project With AVR </h2>
<p>Assuming AVR and python are properly installed on the system, perform the following steps:</p>
<ol>
    <li><b>Open a Command Prompt Terminal</b></li>
    <li><b>Go Into the Directory of the Source Code Using the </b><i>cd</i> <b>Command</b></li>
    <li><b>Find the COM Port the Arduino is Connected to Using the Arduino IDE</b></li>
    <li><b>Execute the Following Python Command</b></li>
    <blockquote>
        <i>*Make sure the path_win_avr variable in the python script is correctly pointing to where avr is installed*</i>
        <br></br>
        <i>*Assuming the microcontroller is connected to com3*</i>
        <pre><code>python compile_script.py 4 com3</code></pre>
    </blockquote>
</ol>

<h2> Video Demonstration </h2>
After successfully compilation, the system should behave like <a href="https://www.youtube.com/watch?v=5PC8ZUvkZkM">this</a>.

<h2> Resources </h2>
<ul>
    <li><a href="https://www.ti.com/lit/ds/symlink/lm35.pdf?ts=1709502402457&ref_url=https%253A%252F%252Fwww.ti.com%252Fproduct%252Fja-jp%252FLM35">LM35 Datasheet</a></li>
    <li><a href="https://ww1.microchip.com/downloads/en/DeviceDoc/Atmel-7810-Automotive-Microcontrollers-ATmega328P_Datasheet.pdf">ATmega328P Datasheet</a></li>
    <li><a href="https://tinusaur.com/guides/avr-gcc-toolchain/">AVR Toolchain Installation Guide</a></li>
    <li><a href="https://www.ladyada.net/learn/avr/index.html">Basic AVR Tutorial</a></li>
    <li><a href="https://kinsta.com/knowledgebase/install-python">How to Install Python</a></li>
</ul>