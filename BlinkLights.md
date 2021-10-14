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

- [X] Catch control C (^c) and make sure the light is off before program exits

I noticed that when the program was running, and I hit control c, if the light was on, it stayed on. I was like, "Dude, now you have to time the exit when the light's off."

**Note**: Catching a control C (SIGINT) is SO much harder and way less intuitive than in Python. Thanks to Tal and his article [Handling Unix Kill Signals in Rust](https://dev.to/talzvon/handling-unix-kill-signals-in-rust-55g6), I was able to get it done. 


## Step Three - Add some CLI arguments


- [X] Accept cli input for how many times to blink light. Limit 1 to 100. 
  - Limit 1 to 100. 
- [X] Accept cli input for delay in seconds.
  - Limit 1 to 10 seconds.

```bash
$ sudo target/debug/blink_lights --blinks 500 --pin 18 --off 2 --on 4
The number of blinks cannot be greater than 100

$ sudo target/debug/blink_lights --blinks 50 --pin 18 --off 2 --on 400
On or off time cannot be greater than 10

```


## Percolator

- Add "list pins" option
  - This may break the "do one thing and one thing well" rule. Since I am probably **not** doing it well, then I may be exempt.
  - Maybe make a list_pins application

- Add blink more than one light
- Wicked Advanced
  - add threaded blinking of several lights

**NOTE**:
I tried to use crate [rust_gpiozero](https://crates.io/crates/rust_gpiozero) with FreeBSD and NetBSD, but I got build errors. I tried [gpio-cdev](https://crates.io/crates/gpio-cdev) with FreeBSD and NetBSD. Don't get me wrong, I still love [FreeBSD](https://www.freebsd.org/) and [NetBSD](https://www.netbsd.org/). Check out [NetBSD Arm Bootable Images](http://www.armbsd.org/arm/) 

Both cargo check and cargo build worked, but running the compiled program returned and error. I **just** wanted to learn Rust
 on the rpi3, so I install Ubuntu. Now, everything works! Including rustup! Now I can start lurn'n me some Rust.
