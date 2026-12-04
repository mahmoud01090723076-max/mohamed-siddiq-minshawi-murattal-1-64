# Exceptions

## Surah 003 (Aal-i-Imraan) - 64k mono set attenuated 3.2 dB

The 64k mono set is encoded from the 128k files. Checked on 2026-12-04.

Measured on the 201 mono files as encoded at master level: -15.6 LUFS integrated,
true peak +2.2 dBTP, and 164 of the 201 files above -1.0 dBTP. The stereo 128k set
built from the same master measures -14.9 LUFS and +0.2 dBTP, and the master itself
already peaks at digital full scale, so the extra headroom loss is introduced by the
64k mono transcode, not by the master.

There are no flat-topped runs in the mono files (longest run of equal samples at the
peak is 2 samples, the same as the master), so this is decoded overshoot rather than
hard clipping. It is still above full scale on playback, so the whole 64k set for this
surah was attenuated by 3.2 dB to bring the set's true peak to -1.2 dBTP.

This is headroom, not loudness normalisation: the loudness of the 64k set is not
normalised to any target, and the 128k set is untouched at the master's own level.
The 64k set now measures -18.9 LUFS integrated, true peak -1.2 dBTP.
