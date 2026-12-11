# Twister

Coordinates the rotation motor and lift servo for a ground phase, an elevated phase and a pause between rides.

[Twister on mini-fair](https://mini-fair.com/en/model/twister/)

[Building instructions](https://mini-fair.com/wp-content/uploads/2025/10/Anleitung_twister.pdf) · [Wiring diagram](https://mini-fair.com/wp-content/uploads/2025/10/wiring_twister.pdf) · [STL files on Cults3D](https://cults3d.com/en/3d-model/game/3d-printable-twister-ride-model-h0)

## Build and upload

1. Copy [`Twister.ino`](Twister.ino) into a folder named `Twister` and open it in the Arduino IDE.
2. In Boards Manager, install the package for the board specified in the wiring diagram. Select your board and serial port under **Tools**.
3. Install **Servo** from Library Manager. Click **Verify** and then **Upload**. Leave the motor supply disconnected during upload.

## Pin assignments

These are the pin numbers used by the sketch. Use the model documentation for the power supply and complete wiring.

| Arduino pin | Connection |
| --- | --- |
| D3 | Motor driver enable (PWM) |
| D5, D6 | Motor driver direction inputs |
| D9 | Lift servo |

## Configuration

Tune `ground_time`, `air_time`, `pause_time` and `max_speed`. The servo travel is set by `pos` and `maxpos`.

## License

The original mini-fair firmware and repository documentation are covered by the [MIT License](LICENSE). See [third-party notices](THIRD_PARTY_LICENSES.md) for the Arduino platform and libraries. Downloadable model files follow the terms on their own listing.
