# Almost Familiar

An electroacoustic composition by Chentao Wang, implemented in Max/MSP.

This directory provides a ZIP archive containing the original Max patch files and instructions for running the work. The rendered audio, project description, and demonstration video are supplied separately in the application portfolio.

## Files

- `《Almost Familiar》.maxpat` - main patch.
- `polypoly.maxpat` - companion voice patch used by `poly~`.

Keep both `.maxpat` files in the same directory and preserve their filenames.

## Requirements

The original project was saved with **Max 9.1.4 on macOS**. Use Max 9.1.4 or a compatible installation.

The main patch uses `abl.dsp.darkhall~` from the **Ableton DSP** package. This object is present in the source computer's Max installation under `C74/packages/ableton-dsp`. If Max reports this object as missing, check that the Ableton DSP package is available in your installation and search path. No third-party binary is redistributed here.

The patch also uses Max/MSP, MC, Gen, and `omx.peaklim~` objects. Static inspection found no references to externally loaded audio files; its buffers are populated during performance.

## Run

1. Download [Almost-Familiar-Max-Project.zip](https://raw.githubusercontent.com/chentaocalvin/chentaocalvin.github.io/main/portfolio-source/almost-familiar/Almost-Familiar-Max-Project.zip), then extract it.
2. Open `《Almost Familiar》.maxpat` in Max with `polypoly.maxpat` in the same folder.
3. Keep the patcher locked. Start with a low listening volume and click the small speaker icon if audio is off.
4. Click the largest green square toggle near the top of the patch to start the piece.
5. Allow the piece to run without interruption. According to the original README, the sound fades out at about **3:00**, and the start toggle resets at about **3:40**. The supplied portfolio recording is approximately **3:02**.

## Credits

The main patch retains its embedded Gigaverb / Sadeharju reverb attribution. The Ableton DSP object is a dependency supplied through Max and is not included as a binary.

## Verification

The two source patches are preserved byte-for-byte from the supplied project. Both parse as JSON, and the local `poly~ polypoly` companion file is included. These are static packaging checks; this publication process did not run Max or independently verify audio playback.
