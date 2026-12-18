# Clutch and Gearbox Simulator

An interactive, browser-based simulator that shows **how a car's clutch and gearbox work** and **how to drive them properly**. Work the pedals and gear lever, watch the parts move in a live cutaway, and get an explanation of what is happening inside the car. Make a mistake and it tells you why it is wrong and what to do instead.

The whole simulator is one HTML file. There is nothing to install or build.

## Getting started

**[Try it live in your browser](https://dodgehmv.github.io/GearShifter/index.html)**

To run it on your own computer instead:

1. Download `index.html`, or clone this repository.
2. Open the file in a modern web browser (Chrome, Edge, Firefox or Safari), for example by double-clicking it.

A keyboard is recommended. A wide window gives the best view.

## Your first drive

### Manual

1. Press <kbd>S</kbd> to start the engine.
2. Hold <kbd>Space</kbd> (clutch) and press <kbd>1</kbd> to select 1st gear.
3. Hold <kbd>↑</kbd> (accelerator) briefly, then release <kbd>Space</kbd>. Leave **Clutch release** set to **gentle**.
4. To change up, ease off <kbd>↑</kbd>, hold <kbd>Space</kbd>, press <kbd>2</kbd>, then release <kbd>Space</kbd>.
5. To stop, hold <kbd>↓</kbd> (brake) and press <kbd>Space</kbd> before the engine stalls.

### Automatic

1. Choose a transmission at the top of the page.
2. Press <kbd>S</kbd> to start the engine.
3. Hold <kbd>↓</kbd> (brake) and press <kbd>D</kbd>.
4. Release <kbd>↓</kbd> and the car creeps. Hold <kbd>↑</kbd> to accelerate.

## Transmission types

| Mode | What you see | Selector | Gears |
| --- | --- | --- | --- |
| **Manual** | Clutch, layshaft gearbox, sliding collars | H-pattern lever | 5 + reverse |
| **Automatic (CVT)** | Torque converter, two pulleys and a steel belt | P R N D S L | Continuously variable |
| **Automatic (torque converter)** | Torque converter, planetary gearsets, shift elements | P R N D S M | 6 + reverse |
| **Automatic (DCT)** | Twin clutch, odd and even shafts, gear preselection | P R N D S M | 7 + reverse |
| **Automated manual (AMT)** | The manual gearbox, worked by a computer | R N D M | 5 + reverse |

## Controls

| Action | Default key | Applies to |
| --- | --- | --- |
| Start / stop engine | <kbd>S</kbd> | All |
| Accelerator | <kbd>↑</kbd> | All |
| Brake | <kbd>↓</kbd> | All |
| Clutch | <kbd>Space</kbd> | Manual |
| Hold clutch down (on/off) | <kbd>V</kbd> | Manual |
| Gears 1 to 5 | <kbd>1</kbd> to <kbd>5</kbd> | Manual |
| Reverse | <kbd>R</kbd> | All |
| Neutral | <kbd>N</kbd> | All |
| Drive | <kbd>D</kbd> | All automatics |
| Park | <kbd>P</kbd> | CVT, torque converter, DCT |
| Sport | <kbd>T</kbd> | CVT, torque converter, DCT |
| Low | <kbd>L</kbd> | CVT |
| Manual mode | <kbd>M</kbd> | Torque converter, DCT, AMT |
| Paddle up / down | <kbd>=</kbd> / <kbd>-</kbd> | Torque converter, DCT, AMT |

You can also drag the pedals down and click the gear lever, selector and buttons.

Use **Change keys** to remap any control. Your choices are saved in the browser. **Reset** puts the car back to its starting state.

## Reading the screen

- **Cutaway:** the engine, transmission, differential and wheels. Orange parts are carrying power. A part outlined in red is being mistreated.
- **Dashboard:** speed (km/h), gear and engine rpm.
- **Message panel:** what the car is doing right now or, after a mistake, **what went wrong, why, and what to do**.
- **Driving steps:** how to move off, change gear, stop and park, shown for the selected transmission.

## Mistakes it catches

Examples include stalling, changing gear without the clutch, dumping the clutch, slipping it for too long, using a gear that is too high or too low, coasting in neutral, pressing accelerator and brake together, and selecting P or R while moving.

Some actions that could damage a real car, such as a change that would over-rev the engine, are blocked and explained.

## Limitations

This is a learning aid, not a substitute for driving lessons.

- The physics is simplified, and cutaway motion is slowed down so you can follow it.
- There is no handbrake, steering or hills.
- The cutaway shows a rear-wheel-drive layout. Most small cars are front-wheel drive.
- Speeds, gear ratios and selector layouts differ between real cars. Follow your car's owner's manual.

## Disclaimer

This is a casual hobby project, put together for fun and curiosity. It is not a professional training tool, and its accuracy is not guaranteed. Do not rely on it for driving or vehicle repair decisions. You use it at your own risk, and the author accepts no liability for any damage, injury or loss arising from its use.

## License

Released under the [MIT License](LICENSE).

## For developers

Everything is in `index.html`, using plain HTML, CSS and JavaScript with a canvas drawing. It has no dependencies.

| Part of the file | Contents |
| --- | --- |
| `<style>` | Layout and theme |
| `<script id="physics">` | Car and transmission models, gearbox control logic, manual fault detection |
| Second `<script>` | Messages, key bindings, controls, drawing and the animation loop |

The physics script does not touch the page, so it can be tested on its own.
