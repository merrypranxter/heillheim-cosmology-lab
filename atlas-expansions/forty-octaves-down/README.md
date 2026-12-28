# Forty Octaves Down

**ATLAS EXPANSION** · Astral Trash (Merry) · Heillheim Cosmology Lab

Play seven colors as a glass organ. A single moving iris collects the contributions of the notes you hold. This develops the idea of independent components forming a larger map in [MEC-001, REC-002](../../cosmology/mechanics.md). The instrument, tuning, and visual interpretation are original contributions to the Celestial Atlas.

## First performance

1. Open [index.html](index.html) in a modern browser. The branch includes a Netlify publish directory and needs no build step. The file also works on its own offline.
2. Tap **Listen**. The three lit keys form a just major chord. Tap **+** once with Third eye selected. Listen for a soft wobble high in the chord. Tap **4 ∶ 5 ∶ 6** to bring the overtones back together.
3. Drag sideways on the iris to tune the selected color. Drag vertically to twist the folds. Tap a color to change its on/off state and select it. Moving its slider brings a silent voice back in.
4. Use **Shape** to change the geometry, mutate it or randomize the combination. **Video** loops and refracts a local clip. The original soundtrack stays muted.
5. In **Save**, choose a frame and capture a PNG or record your performance. Enable sound before recording to include the instrument. The browser chooses the supported MP4 or WebM encoder. Leave the tab visible, then press Stop to download or share. Captures and settings stay in memory until you reload.

## Sing in color

Open **Sing** and try a synthetic vowel, open a local recording, or enable the microphone on the HTTPS site. The synthetic glide is generated inside the instrument. Try holding a steady pitch while moving between “oo” and “ah.” The partials that carry the most energy change as you move your mouth. The seven meters represent those spectral bands, and the strongest mapped peak supplies the numerical readout. This peak can be an overtone.

- **Fold octaves** chooses the smallest integer octave lift that reaches the red edge at 700 nm. Frequencies that then overshoot 380 nm are omitted. This is the default for voices.
- **Exact ×2⁴⁰** applies precisely forty doublings to every detected peak. Only about 389.5 to 717.5 Hz maps to the selected visible range. A low voice can still paint through its overtones.
- **Afterglow** controls how long the color history takes to travel from the pupil to the outer glass. **Sensitivity** adjusts analysis gain. Drag horizontally for zoom and vertically for twist.
- **Shape**, **Video**, and **Save** keep the live input running. Return to **Play**, use the stop control, or hide the page to end the input. The instrument processes audio locally and does not monitor live microphone sound through the speakers. In **Save**, enable **Include input audio in video** before recording if you want the input soundtrack. The switch starts off for each session.

The analyser uses 4,096 samples (8,192 above 64 kHz) and estimates peaks by fitting a parabola to three neighboring log amplitudes. The shader follows the strongest peak per color band and a 48-sample radial history. Colors and frequency estimates are approximate. A useful calibration check is a 220 Hz sinusoid. Fold mode should report about 620 nm at +41 octaves. Exact mode should show no visible peak. A 440 Hz sinusoid should reach the same color at +40 in both modes.

## Tuning

For a vacuum wavelength in nanometers, the base pitch in hertz is

    f = 299792458 × 10⁹ / (wavelength × 2⁴⁰)

Forty halvings put the spectrum in a comfortable register. The octave menu changes the exponent to 39 or 41. Each voice adds a suboctave and second and third harmonics. Pitch labels show the nearest equal-tempered note at A4 = 440 Hz with a deviation in cents. The instrument retains the fractional frequency.

| Voice | Pigment | Wavelength (nm) | Pitch (Hz) |
| --- | --- | ---: | ---: |
| Root | Red | 660 | 413.12 |
| Sacral | Orange | 605 | 450.68 |
| Solar plexus | Yellow | 580 | 470.10 |
| Heart | Green | 528 | 516.40 |
| Throat | Blue | 470 | 580.13 |
| Third eye | Indigo | 440 | 619.68 |
| Crown | Violet | 410 | 665.02 |

The chosen red, green, and indigo wavelengths have reciprocals in the ratio 4 ∶ 5 ∶ 6. At 440 nm, indigo's second harmonic coincides with red's third. A move to 441 nm gives a difference of about 2.81 Hz. That difference drives a slower deformation of the iris at one sixteenth of the beat rate, capped at 1.4 cycles per second before the motion control. Each voice also drives a separate phase at its pitch divided by 4,096. The renderer uses stylized RGB pigments and a logarithmic polar field.

This is a sonification. The wavelengths are adjustable artistic choices and the chakra names are symbolic. The artwork makes no claim of therapeutic effects or physical activation.

## Browser checks

- At default settings, Third eye should read 440 nm and 619.68 Hz. One increment should show 441 nm, 618.28 Hz, and a 2.81 Hz beat. The chord button should restore 0.00 Hz.
- Test Solo, All seven, Mutate, Random, Undo, pause, and reopening controls after hiding them.
- In Video, load a local clip, check orientation, move the mix slider and remove the clip. No network service is used.
- With audio on, save a portrait still and record a short performance. Verify a 720 × 1280 frame and an audible soundtrack. Check the native share sheet on a phone. Recording needs canvas capture and MediaRecorder. A simpler Canvas 2D drawing is available without WebGL 2.

## References

- [NIST · Speed of light in vacuum](https://physics.nist.gov/cuu/Constants/Value/c.html)
- [NASA · Visible light](https://science.nasa.gov/ems/09_visiblelight/)
- [UNSW · Frequency and pitch](https://www.animations.physics.unsw.edu.au/jw/frequency-pitch-sound.htm)
