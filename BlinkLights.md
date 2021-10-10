# Blinking Lights

Simple, 'get your feet on the ground' project to blink lights using rust and rpi3 gpio interface.
Using Ubuntu as an OS. 

```bash
cat /etc/lsb-release 
DISTRIB_ID=Ubuntu
DISTRIB_RELEASE=21.04
DISTRIB_CODENAME=hirsute
DISTRIB_DESCRIPTION="Ubuntu 21.04"
```

**Note to self and other noobs** - Outline what you want, but don't be to detailed or spend to much time planning... code, code, code.


## Step One - Getting Started, Enlightenment

- [X] Turn light on, wait, turn light off. Hard code pin and timer.
- [X] Loop turning light on, wait, turning light off. Hard code pin and timer. 

## Step Two - Exit, lights off!

- [ ] Catch control C (^c) and make sure the light is off before program exits

I noticed that when the program was running and I hit control c, if the light was on, it stayed on. I was like, "Dude, now you have to time the exit when the light's off."


## Step Three - Add some CLI arguments


- [ ] Accept cli input for how many times to blink light. Limit 1 to 100. 
  - Limit 1 to 100. 
- [ ] Accept cli input for delay in seconds.
  - Limit 1 to 5 seconds.


## Percolator

- Add "list pins" option
  - This may break the "do one thing and one thing well" rule. Since I am probably **not** doing it well, then I may be exempt.
  - Maybe make a list_pins application

- Add blink more than one light
- Wicked Advanced
  - add threaded blinking of several lights

**NOTE**:
I tried to use crate rust_gpiozero with FreeBSD and NetBSD, but I got build errors. I tried gpio-cdev with FreeBSD and NetBSD. 
Both cargo check and cargo build worked, but running the compiled program returned and error. I **just** wanted to learn Rust
 on the rpi3, so I install Ubuntu. Now, everything works! Including rustup!

