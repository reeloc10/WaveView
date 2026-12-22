# WaveView

Edited by: reeloc10

Assisted by: Gemini

WaveView allows viewing waveform files produced by hardware simulation tools like Verilator and Icarus Verilog.

## Development Setup

See `FORK.md` for fork details, build instructions and licensing notes.

Tested on Fedora 45.

## Debugging Unit Test Failures

> [!CAUTION]
> Has not been tested.

For Mockito failures, you can do enable verbose logging as follows:

At the top of the file, import the following:

    import static org.mockito.Mockito.withSettings;

Then modify the place where the mock is created to add verbose logging parameter, e.g.

    WaveformBuilder builder = mock(WaveformBuilder.class, withSettings().verboseLogging());
