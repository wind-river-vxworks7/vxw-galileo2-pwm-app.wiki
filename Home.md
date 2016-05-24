# Galileo Gen2 PWM Example

## Introduction

This document describes an example program that demonstrates the use of PWM on an Intel Galileo Gen2 board.  It uses the VxWorks-7 GPIO interface to blink a LED attached to IO Pin 13.

## Required Hardware

In order to run this example you need:

* Intel Galileo Gen2 board connected to the Helix Application Cloud.
* A [Grove Base Shield](http://www.seeedstudio.com/depot/Grove-Base-Shield-p-754.html) plugged into the Galileo expansion connector
* A [Grove LED](http://www.seeedstudio.com/depot/Grove-Green-LED-p-1144.html) plugged into the D6 connector of the Grove Adapter

Connect the supplied cable (not shown) between D6 and the LED module.

![](https://github.com/wind-river-vxworks7/vxw-galileo2-pwm-app/blob/master/images/intel-galileo-gen2-pwm.png)

## Create the Project

From the Helix App Cloud select __Create new project__. When the dialog box appears, enter a __Project name__, and select the _GalileoPWM_ example from the drop-down of __Project templates__.

## Example Walk Through

Most of the pins on the Galileo Gen2 Arduino interface have multiple functions.    So, before we can start using the PWM controller we need to route the proper signals PWM output pin.  This table shows the setup we need:

| GPIO PIN | Direction | Value  |
|:--------:|:---------:|:------:|
|20        | Output    | 0      |
|2         | Input     |  N/A   |
|68        | Output    | 1      | 


### Step 1 - Allocate the Required Pins

According to our table, we need three GPIO pins setup to enable the PWM output on D6 of the Grove Base Shield.  This is implemented in the `setup()` function within main.c.  We use some helper functions from the [GalileoGPIO](galileo_gpio_example.md) to set these up.

``` cpp
    if (gpio_alloc(20))
        error_exit("Allocating GPIO20");
    if (gpio_set_direction(20, "out"))
        error_exit("Setting GPIO20 direction");
    if (gpio_write_pin(20,"0"))
        error_exit("Setting GPIO20 to 0");

    /* Set GPIO pin 2 as input */
    if (gpio_alloc(21))
        error_exit("Allocating GPIO21");
    if (gpio_set_direction(21, "in"))
        error_exit("Setting GPIO21 direction");

    /* Set GPIO pin 68 as output HIGH (sets up MUX for PWM) */
    if (gpio_alloc(68))
        error_exit("Allocating GPIO68");
    if (gpio_set_direction(68,"out"))
        error_exit("Setting GPIO68 direction");
    if (gpio_write_pin(68,"1"))
        error_exit("Setting GPIO68 value");
        
```
### Step 2 - Display the number of PWM channels

The pwmGlow() function in main.c starts off by finding out the number of PWM channels and displaying them.  The code block looks like this:

``` cpp
   fd = open("/sys/class/pwm/pwmchip0/npwm", O_RDWR, 0664);
   if (fd < 0)
       error_exit("Error opening number of PWMs");
   memset(buf, 0, sizeof(buf));
   bytes = read(fd, buf, sizeof(buf));
   printf("Found %s PWM channels\n", buf);
   close(fd);
```
Reading the *npwm* file for the appropriate controller returns the number of channels.

### Step 3 - Setting the PWM period

The PWM period is set by writing the number of microseconds to the *period* file.  Note that the interfaces expects an ASCII string, not a binary value:

``` cpp
  fd = open("/sys/class/pwm/pwmchip0/pwm5/period", O_RDWR, 0664);
    if (fd < 0)
        error_exit("Error opening PWM5 period");
    
    period = 200*1000; /* 200 uS */
   
    length = snprintf(buf, sizeof(buf), "%d", period);
    bytes = write(fd, buf, length*sizeof(char));

    (void)close(fd);
```

### Step 4 - Reading and writing the PWM polarity

The PWM controller supports inverting the output polarity by writing the *polarity* file with the string "normal" or "inversed".  These strings will be returned during a `read()`.  The example code defines __INVERSE_POLARITY__ at the top of main.c.  Set it to 1 to view the effects of inverse polarity.

``` cpp
    /* Set the polarity */
    fd = open("/sys/class/pwm/pwmchip0/pwm5/polarity", O_RDWR, 0664);
    if (fd < 0)
        error_exit("Error opening PWM5 polarity");
    
    length = snprintf(buf, sizeof(buf), (INVERSE_POLARITY == 1 ? "inversed" : "normal") );

    bytes = write(fd, buf, length*sizeof(char));
    if (bytes != length)
        error_exit("Error setting PWM polarity");

    /* Read the polarity */    
    (void)read(fd, buf, sizeof(buf));
    printf ("Polarity is %s\n", buf);

```

### Step 5 - Enable the PWM output

To turn the PWM controller on/of we `write()` to the *enable* file. It expects an ASCII "1" or "0".  Alternately, we can `read()` it to find out the state of the controller.

``` cpp
    enableFd = open("/sys/class/pwm/pwmchip0/pwm5/enable", O_RDWR, 0664);
    if (enableFd < 0)
        error_exit("Error opening PWM enable");

    enabled = 1; /* enable */
    length = snprintf(buf, sizeof(buf), "%d", enabled);
    bytes = write(enableFd, buf, length*sizeof(char));
    if (bytes != length)
        error_exit("Error enabling PWN output signal");
```

### Step 6 - Set the PWM duty cycle

The example uses the PWM duty cycle to dim/brighten the LED, giving it the effect of "glowing".  As with other aspects of the PWM interface, the *duty_cycle* file is used.  

``` cpp
    /* Open the PWM duty cycle */
    dutyFd = open("/sys/class/pwm/pwmchip0/pwm5/duty_cycle", O_RDWR, 0664);
    if (dutyFd < 0)
        error_exit("Error opening PWM duty cycle");
```

The remainder of the demo runs a continuous loop that increases/decreases the duty cycle of the PWM output.  Every 4th cycle, it will turn the LED off for one cycle.  You can vary the rate by changing the __INCREMENT__ macro.  The upper and lower bounds are defined by __MAX_PERCENT__ and __MIN_PERCENT__.
   

## Further Reading

Most of the physical pins on the Galileo Gen2 Board can perform more than one function.  The GPIO device driver is used to "steer" signals through various multiplexers and level-shifters to accomplish this.  Here are some good references:

* [PWM Theory](http://en.wikipedia.org/wiki/Pulse-width_modulation) Explains PWM theory
* [PWM Video](http://afrotechmods.com/tutorials/2011/11/28/pulse-width-modulation-pwm-tutorial) Interesting video regarding PWM
* [Emutex Labs Getting Started With Intel Galileo Gen 2](http://www.emutexlabs.com/component/content/article?id=203:getting-started-with-intel-galileo-gen-2) This is a great page that describes how to use the board from Arduino or Linux.  VxWorks-7 follows what it says about Linux.
* [Galileo Gen2 Schematics](http://download.intel.com/support/galileo/sb/galileo_fabh_schem_120514.pdf) for those like "Luke" that "use the source".   


